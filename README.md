# EVREN + OpenCode + Graphify + Hugging Face — Kamu Yönetimi ve Mevzuat Analizi için Açık Kaynak Başlangıç Deposu

Bu depo, **Türkçe kamu yönetimi ve idare hukuku** alanında çalışan geliştiriciler, araştırmacılar ve kamu kurumlarındaki teknik ekipler için hazırlanmış bir **başlangıç (starter) şablonudur**. Amaç; yerel/ulusal bir dil modeli altyapısı (**EVREN LLM API**) ile bir kodlama ajanını (**OpenCode**), bir **bilgi grafiği (knowledge graph) motorunu** (**Graphify**) ve açık model/veri kaynağını (**Hugging Face**) tek bir uçtan uca mimaride birleştirmektir.

Depodaki temel tez şudur: *Mevzuat gibi yüksek hacimli, birbirine atıf yapan ve sık değişen metinlerde, ham metni her sorguda modele göndermek yerine metni bir bilgi grafiğine dönüştürüp yalnızca ilgili alt grafiği bağlama vermek, token tüketimini belirgin biçimde düşürürken yanıt kalitesini artırır.*

---

## 1. Neden Bu Mimari?

Kamu yönetimi alanındaki tipik bir soru şudur:

> "4734 sayılı Kanun kapsamında doğrudan temin sınırı nedir, hangi hallerde uygulanır ve 2024 yılındaki değişiklikten sonra hangi usul geçerlidir?"

Bu soruya klasik **RAG (Retrieval-Augmented Generation)** yaklaşımıyla cevap verildiğinde, benzer görünen onlarca madde parçası (chunk) bağlama eklenir. Bu hem bağlam penceresini şişirir hem de modelin dikkatini dağıtır. Buna karşılık soru, bir **bilgi grafiği** üzerinde düğüm (madde, kurum, kavram, tarih) ve kenar (atıf, değiştirir, yürürlükten kaldırır, yetkilendirir) ilişkileriyle ifade edildiğinde:

- Yalnızca **sorunun dokunduğu alt grafik** bağlama alınır.
- **Atıf zincirleri** (A maddesi → B yönetmeliği → C tebliği) tek adımda izlenebilir.
- **Zaman/versiyon** bilgisi düğüm özelliği olarak taşınır; "hangi tarihte hangi metin geçerliydi" sorusu yapısal olarak yanıtlanır.

---

## 2. Bileşenler

| Bileşen | Rol | Bu depodaki yeri |
|---|---|---|
| **EVREN LLM API** | OpenAI-uyumlu yerel/ulusal dil modeli servisi (sohbet, kod, çıkarım) | `provider.evren` bloğu |
| **OpenCode** | Terminal/ajan tabanlı geliştirme ortamı; model, MCP ve eklenti yönetimi | `opencode.example.jsonc` |
| **Graphify** | Kod, belge ve metinlerden kalıcı bilgi grafiği üreten motor (god node, topluluk tespiti, sorgu/yol/explain) | `graphify` eklentisi + `graphify-out/` |
| **Hugging Face** | Açık model yönlendirici (Router), MCP sunucusu, veri seti ve model depoları | `provider.huggingface`, `mcp.hf-mcp` |

### 2.1 EVREN LLM API

EVREN, OpenAI Chat Completions ile uyumlu bir uç nokta sunar. OpenCode tarafında `@ai-sdk/openai-compatible` sağlayıcısı üzerinden tanımlanır. Bu sayede OpenCode'un tüm yetenekleri (dosya düzenleme, terminal, alt-ajanlar) kurum içi/ulusal bir model üzerinde çalışabilir; veri kurum dışına çıkmaz.

**Önemli:** API anahtarı asla depoya yazılmaz. Şablonda `{env:EVREN_API_KEY}` yer tutucusu kullanılır; OpenCode bu ifadeyi çalışma zamanında ortam değişkeninden okur. Alternatif olarak `{file:~/.config/opencode/.evren-key}` biçiminde dosyadan okuma da desteklenir — bu durumda anahtar dosyası `.gitignore` içinde olmalıdır.

### 2.2 OpenCode

OpenCode; model sağlayıcıları, MCP sunucuları, eklentiler, izinler ve alt-ajanlar için tek bir JSONC yapılandırma dosyası kullanır. Bu depodaki `opencode.example.jsonc` dosyası, gerçek anahtar içermeyen, kopyalanıp doldurulabilir bir iskelettir.

Temel yapılandırma eksenleri:

- `provider` — model sağlayıcıları (EVREN, Hugging Face Router)
- `model` / `small_model` — varsayılan ve hafif görev modeli
- `mcp` — Model Context Protocol sunucuları (ör. `hf-mcp`)
- `plugin` — Graphify gibi yerel eklentiler
- `permission` — dosya yazma / komut çalıştırma izinleri

### 2.3 Graphify

Graphify, herhangi bir girdiyi (kod tabanı, doküman seti, PDF, mevzuat metni) kalıcı bir bilgi grafiğine dönüştürür. Çıktı `graphify-out/` altında yaşar ve oturumlar arasında korunur. Sağladığı sorgu yüzeyleri:

- **God node'lar** — grafiğin merkezî, en çok bağlanan kavramları (ör. "idari işlem", "kamu görevlisi")
- **Topluluk tespiti (community detection)** — birbiriyle sıkı ilişkili mevzuat kümeleri (ör. ihale mevzuatı, personel mevzuatı)
- **`query` / `path` / `explain`** — soru bazlı alt grafik çıkarımı, iki kavram arasındaki atıf yolunun izlenmesi, bir düğümün komşuluk bağlamının açıklanması

Mevzuat analizinde bu, "hangi yönetmelik hangi kanun maddesine dayanıyor" sorusunu bir **yol (path) sorgusuna** indirger.

### 2.4 Hugging Face

Üç ayrı işlevde kullanılır:

1. **Model Router** — `https://router.huggingface.co/v1` üzerinden açık modellere (Qwen, DeepSeek, Gemma) erişim; `{env:HF_TOKEN}` ile kimlik doğrulama.
2. **HF MCP** — `https://huggingface.co/mcp` uzak MCP sunucusu; Hub üzerinde arama, model/veri seti inceleme.
3. **Veri ve model depoları** — fine-tuning veri setleri ve eğitilmiş modellerin barındırılması. Bu depoya eşlik eden örnek veri seti: [`umutkus15/tr-kamu-yonetimi-mevzuat-ornek`](https://huggingface.co/datasets/umutkus15/tr-kamu-yonetimi-mevzuat-ornek).

---

## 3. Mimari Akış

```
                       ┌──────────────────────────────┐
                       │   Mevzuat / doküman kaynağı  │
                       │  (kanun, yönetmelik, tebliğ) │
                       └──────────────┬───────────────┘
                                      │  toplama + normalizasyon
                                      ▼
                       ┌──────────────────────────────┐
                       │        Graphify              │
                       │  düğüm: madde/kurum/kavram   │
                       │  kenar: atıf/değiştirir/...  │
                       └──────────────┬───────────────┘
                                      │  graphify-out/ (kalıcı)
                                      ▼
   ┌────────────┐        alt grafik  ┌──────────────────────────────┐
   │  Kullanıcı │───────sorgu───────▶│  OpenCode (ajan)             │
   │  sorusu    │                    │  graphify query / path       │
   └────────────┘                    └──────────────┬───────────────┘
                                                    │  küçük, hedefli bağlam
                                                    ▼
                                     ┌──────────────────────────────┐
                                     │  EVREN LLM API (OpenAI uyumlu)│
                                     │  + HF Router (yedek/karşılaştırma)│
                                     └──────────────┬───────────────┘
                                                    ▼
                                     ┌──────────────────────────────┐
                                     │  Yanıt + kaynak atıf zinciri │
                                     └──────────────────────────────┘
```

Kritik nokta: modele giden bağlam, **soruya özgü alt grafiktir**, tüm mevzuat korpusu değildir.

---

## 4. Kurulum

### 4.1 Ön koşullar

- Python 3.10+ ve `git`
- OpenCode (terminal veya masaüstü sürümü)
- EVREN API erişimi (uç nokta + anahtar)
- Hugging Face hesabı ve `HF_TOKEN` (yazma izinli)

### 4.2 Depoyu klonlama

```bash
git clone https://github.com/umutkus15/evren-opencode-graphify-starter.git
cd evren-opencode-graphify-starter
```

### 4.3 Ortam değişkenleri

Anahtarları **yalnızca ortam değişkeni** olarak tanımlayın. Dosyaya yazmayın.

PowerShell (kalıcı, kullanıcı kapsamı):

```powershell
setx EVREN_API_KEY "buraya-kendi-anahtariniz"
setx HF_TOKEN "hf_buraya-kendi-tokeniniz"
```

Bash / zsh:

```bash
export EVREN_API_KEY="buraya-kendi-anahtariniz"
export HF_TOKEN="hf_buraya-kendi-tokeniniz"
```

> `setx` ile tanımlanan değişkenler yeni terminal oturumlarında geçerli olur. Mevcut oturum için `$env:EVREN_API_KEY = "..."` kullanın.

### 4.4 OpenCode yapılandırması

```bash
# Linux / macOS
cp opencode.example.jsonc ~/.config/opencode/opencode.jsonc

# Windows (PowerShell)
Copy-Item opencode.example.jsonc "$env:USERPROFILE\.config\opencode\opencode.jsonc"
```

Ardından dosyayı kendi model tercihlerinize göre düzenleyin. **Anahtar alanlarına değer yazmayın**; `{env:EVREN_API_KEY}` ve `{env:HF_TOKEN}` yer tutucularını olduğu gibi bırakın.

### 4.5 Graphify

```bash
# Graphify'ı çalışma dizinine kur
graphify init

# Mevzuat klasörünü grafiğe dönüştür
graphify add ./mevzuat

# Grafik oluştur (ilk seferde uzun sürebilir)
graphify build
```

OpenCode içinden kullanım:

```
graphify query "doğrudan temin sınırı ve istisna halleri"
graphify path "4734 sayılı Kanun m.22" "Kamu İhale Genel Tebliği"
graphify explain "idari işlem"
```

### 4.6 Hugging Face veri seti

```python
from huggingface_hub import HfApi

api = HfApi()  # HF_TOKEN ortam değişkeninden okunur
api.upload_file(
    path_or_fileobj="train.jsonl",
    path_in_repo="train.jsonl",
    repo_id="umutkus15/tr-kamu-yonetimi-mevzuat-ornek",
    repo_type="dataset",
)
```

---

## 5. Token Tasarrufu: Nicel Mantık

Klasik RAG ile Graphify tabanlı bağlam arasındaki fark, *kaç chunk gönderildiği* değil, *hangi chunk'ların gönderildiğidir*.

| Yaklaşım | Tipik bağlam hacmi | Atıf takibi | Güncellik yönetimi |
|---|---|---|---|
| Tüm korpusu bağlama vermek | Çok yüksek (pencere taşması) | Modelin çıkarımına bağlı | Zayıf |
| Vektör benzerliği (top-k RAG) | Orta–yüksek (k tekrarlı, alakasız parçalar) | Zayıf | Zayıf |
| **Graphify alt grafiği** | **Düşük (yalnızca komşuluk)** | **Yapısal (kenarlar)** | **Düğüm özelliği olarak güçlü** |

Somut kazanç üç kaynaktan gelir:

1. **Bağlam küçülmesi** — soruya komşu düğümler ve doğrudan atıflar yeterlidir; benzerlik aramasının getirdiği "neredeyse alakalı" parçalar elenir.
2. **Tekrarlı gönderimin azalması** — aynı alt grafik çok sayıda soruda yeniden kullanılır; grafik bir kez kurulur, defalarca sorgulanır.
3. **Yeniden deneme (retry) maliyetinin düşmesi** — yapısal atıf zinciri modele hazır verildiği için "hangi maddeyi kastediyorsunuz" belirsizliği azalır.

> **Ölçüm önerisi:** Kazancı iddia etmek yerine ölçün. Aynı 50 soruyu (a) top-k RAG, (b) Graphify alt grafiği ile yanıtlayın; girdi token sayısı, yanıt doğruluğu ve atıf doğruluğunu karşılaştırın. Depo, böyle bir değerlendirme betiği eklenmeye uygundur.

---

## 6. Kamu Yönetimi ve Mevzuat Analizinde Kullanım Örnekleri

| Görev | Graphify sorgusu | Beklenen çıktı |
|---|---|---|
| Yetki devri zinciri | `path "Bakan" "mahalli idare"` | Yetki devri kenarları boyunca yol |
| Değişiklik etkisi | `explain "geçici madde"` | Hangi maddelerin etkilendiği |
| Kurumsal sorumluluk | `query "hangi kurum denetler"` | Kurum düğümleri ve `denetler` kenarları |
| Kavram tutarlılığı | `query "idari işlem türleri"` | Topluluk içi kavram kümesi |

**Uyarı:** Bu depo bir hukuki danışmanlık aracı değildir. Üretilen çıktılar taslaktır; nihai değerlendirme yetkili uzman ve güncel Resmî Gazete metni ile doğrulanmalıdır.

---

## 7. Güvenlik ve Veri Koruma

- Depoda **hiçbir gerçek API anahtarı, token veya parola** bulunmaz; yalnızca `{env:...}` yer tutucuları vardır.
- `.gitignore`; `.env`, `*.key`, `auth.json`, `graphify-out/` gibi hassas/üretilen dosyaları dışlar.
- Kamu verisiyle çalışırken kişisel veri (KVKK kapsamı) içeren belgeleri grafiğe eklemeden önce maskeleme uygulayın.
- Kurum içi kullanımda EVREN sağlayıcısını tercih edin; dış sağlayıcıya veri gönderimi kurum politikanıza tabidir.

---

## 8. Depo Yapısı

```
evren-opencode-graphify-starter/
├── README.md                 # bu dosya
├── opencode.example.jsonc    # anahtarsız OpenCode yapılandırma şablonu
└── .gitignore                # hassas dosya ve üretilen çıktıları dışlar
```

---

## 9. Katkı

1. Depoyu çatallayın (fork).
2. Anlamlı bir dal açın: `git checkout -b ozellik/kisa-aciklama`
3. Değişikliği commit'leyin ve itme (push) yapın.
4. Pull request açın; değişikliğin hangi mevzuat/kullanım senaryosunu iyileştirdiğini belirtin.

Katkılarda **anahtar sızıntısı olmaması** ve **Türkçe terminoloji tutarlılığı** göz önünde bulundurulur.

---

## 10. Lisans

Bu şablon MIT lisansı altında sunulmaya uygundur. Kullanılan üçüncü taraf bileşenler (OpenCode, Graphify, Hugging Face istemcileri) kendi lisanslarına tabidir.

---

## Kaynaklar

- OpenCode yapılandırma şeması: `https://opencode.ai/config.json`
- Hugging Face Router: `https://router.huggingface.co/v1`
- Hugging Face MCP: `https://huggingface.co/mcp`
- Örnek veri seti: `https://huggingface.co/datasets/umutkus15/tr-kamu-yonetimi-mevzuat-ornek`
