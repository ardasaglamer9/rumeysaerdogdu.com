# CLAUDE.md

Bu dosya, Claude Code'un (claude.ai/code) bu depoda çalışırken uyması gereken rehberdir.

## Proje

Klinik Psikolog Rümeysa Sağlamer'in tanıtım ve blog sitesi. **Jekyll** ile üretilir, **GitHub Pages** tarafından otomatik derlenip yayınlanır.

Yayınlama akışı: `main` dalına push → GitHub Pages depoyu derler → yayınlar. Elle yapılacak bir adım yoktur.

Alan adı `rumeysasaglamer.com`; DNS Guzel Hosting'de, apex A kayıtları GitHub Pages'e (`185.199.108–111.153`) bakar, `www` ise `ardasaglamer9.github.io`'ya. TLS sertifikasını GitHub otomatik üretir ve yeniler.

Kökteki **`CNAME` dosyası yayın için zorunludur** — GitHub Pages özel alan adını oradan okur. Silme, içeriğini değiştirme.

> Tarihçe: Site 6 Ağustos 2026'da Netlify'a taşınmıştı, sonra GitHub Pages'e geri döndü. `netlify.toml` kullanılmıyor.
>
> 10 Ekim 2026'da alan adı `rumeysaerdogdu.com` → `rumeysasaglamer.com` olarak değişti (soyadı değişikliği). Eski alan adı ayrı bir depodan yeni adrese yönlendiriliyor; DNS'i hâlâ GitHub Pages'e bakıyor ve **`MX` kaydı Guzel Hosting'de duruyor** — `info@rumeysaerdogdu.com` adresi bu sayede çalışmaya devam ediyor. Yeni posta kutusu açılınca `_config.yml` içindeki `contact.email` güncellenecek.

Sitenin tamamı Türkçe ve tek dillidir (`lang: tr`).

## Klasör yapısı

```
_config.yml          → Site bilgileri (TEK KAYNAK): başlık, açıklama, yazar, iletişim, ofis, MENÜ
_includes/
  head.html          → <head>: SEO etiketleri, Open Graph, JSON-LD yapısal veri
  nav.html           → Üst menü (site.nav üzerinden döner)
  footer.html        → Alt bilgi — iletişim/adres/sosyal (site.contact, site.office'ten okur)
  banner.html        → Sayfa başı başlık bloğu (H1 + animasyon)
  scripts.html       → Animasyonlar + otomatik İçindekiler üretimi
_layouts/
  default.html       → Genel sayfa şablonu (head + nav + içerik + footer + scripts)
  post.html          → Blog yazısı şablonu (özet, içindekiler, S.S.S., ilgili yazılar, yazar kutusu)
  redirect.html      → Eski adresten yeni adrese yönlendirme
  alan.html          → Uzmanlık alanı sayfası (kısa üst kısım + her sayfada aynı alt bantlar)
_alanlar/            → UZMANLIK ALANI SAYFALARI (Markdown), adres permalink'ten
_data/alanlar.yml    → Uzmanlık alanlarının listesi ve sırası (ana sayfa kutuları, "Diğer alanlar")
_data/surec.yml      → Görüşme sürecinin 4 adımı (ana sayfa + alan sayfaları)
_posts/              → BLOG YAZILARI (Markdown) — dosya adı: YYYY-AA-GG-yazi-adi.md
assets/css/style.css → (kaynak stiller)
style.css            → Kök dizindeki stil dosyası
index.html           → Ana sayfa
blog.html            → Blog listesi (adres: /blog/), arama kutusu ve konu süzgeci
arama.json           → Blog aramasının dizini (yazılardan otomatik üretilir, elle düzenlenmez)
404.html             → Özel "sayfa bulunamadı"
r-*.html             → Eski adreslerden yönlendirme dosyaları — SİLME
sitemap.xml, robots.txt → SEO
CNAME                → Özel alan adı — GitHub Pages bunu okur, SİLME
netlify.toml         → Kullanılmıyor (Netlify döneminden kalma)
Gemfile              → Jekyll bağımlılıkları
*.png / *.jpeg / favicon* → Görseller, logolar, favicon'lar (kök dizinde)
```

> Kökteki `banner.html` ve `threads.html`, `_includes/` içindekilerin eski kopyalarıdır;
> hiçbir yerden çağrılmazlar ve `_config.yml`'deki `exclude:` ile yayından çıkarılmıştır.
> Gerçek olanlar `_includes/` içindedir.

> Ayrıntılı, kullanıcıya dönük kurulum notları için `KURULUM.md` dosyasına bakın. Bu dosyayla çelişecek bir değişiklik yaparsan `KURULUM.md`'yi de güncelle.

## Sık yapılan işler — ne nerede düzenlenir

### Menü
`_config.yml` içindeki `nav:` listesi. Tek değişiklik tüm sayfalara yansır — nav'ı elle bir HTML dosyasına yazma. Aktif sekme vurgusu `nav.html` içinde otomatiktir (blog yazılarında "Blog" aktif sayılır).

### İletişim ve adres bilgileri
`_config.yml` içindeki `contact:` (e-posta, Instagram) ve `office:` (ofis adı, adres) bölümleri. `footer.html` ve `head.html` içindeki yapısal veri bu değerlerden okur; bu bilgileri şablonlara elle gömme.

### İletişim formu
`_includes/iletisim-formu.html` (iletişim sayfasında). `contact.form_action` boşsa form ziyaretçinin e-posta uygulamasını açar; doluysa o servise gönderir. Form bilerek sağlık bilgisi istemez ve yalnızca "okudum ve anladım" onayı alır (KVKK 2026/347 ilke kararı: açık rıza gereksizse istenmez). Alan eklerken `aydinlatma-metni.html`'deki "Hangi bilgiler işlenir?" listesini de güncelle.

Formun üstündeki davet metni tek yerden gelir: `_config.yml` → `contact.on_gorusme_metni`. Görünen form kısa tutulur (ad, telefon, e-posta); isteğe bağlı her şey (görüşme tercihi, uygun zaman, not) katlanır bölümdedir. Yanıt süresi gibi söz veren ayrıntı ("2 iş günü") yazma. Düğmenin altındaki güven cümlesi aydınlatma metniyle aynı şeyi söylemeli.

### Ziyaret ölçümü
`_config.yml` → `analytics.provider` (boşsa kapalı; `goatcounter` | `plausible` | `umami`) ve ilgili kimlik; kod `_includes/analytics.html`'de, olay adları ve açma adımları `KURULUM.md` → "Ziyaret ölçümü"nde.

### Yeni blog yazısı ekleme
`_posts/` klasörüne `YYYY-AA-GG-yazi-adi.md` biçiminde bir dosya oluştur. Front matter şablonu:

```yaml
---
title: "Yazı Başlığı"
seo_title: "Arama sonucunda görünecek başlık (opsiyonel)"
description: "Google'da görünecek ~150 karakterlik açıklama."
keywords: "anahtar, kelimeler"
category_name: "Şema Terapi"        # kart etiketi / breadcrumb
thumb: sarmal                       # blog kartı deseni: halkalar | sarmal | dugum | dalga (boşsa yaprak)
thumb_color: t2                     # kart zemini: t1 yeşil | t2 altın | t3 lila | t4 kiremit (boşsa sırayla)
cover: "/assets/blog/yazi-adi/kapak.jpg"     # kapak fotoğrafı, 1600x900; başlığın arkasında marka gradyanıyla görünür
cover_alt: "Fotoğrafın kısa tarifi"
paylasim: "/assets/blog/yazi-adi/paylasim.jpg" # 1200x630, başlık gömülü; WhatsApp/Instagram önizlemesi
image: "/gorsel-adi.jpg"            # (eski, opsiyonel) yazı başında ayrı bir görsel, 1280x720
image_alt: "Görselin kısa tarifi"
permalink: /yazi-adi/               # adres — .html'siz
last_modified_at: 2026-12-01         # yazı sonradan güncellendiyse (opsiyonel; yapısal veride "güncellenme" tarihi olur)
excerpt_text: "Blog listesindeki kartta görünecek kısa özet."
summary: "Yazının başındaki Özet kutusunda görünecek metin."
faq:
  - q: "Soru?"
    a: "Cevap."
---

## İlk başlık

Metin...
```

Yazı içi fotoğraflar (her yazıda en az 4): `assets/blog/<yazi-adi>/1.jpg`…`4.jpg` (1200x800), metinde bir bölümün ilk paragrafından sonra, önünde ve ardında boş satırla:
`{% include gorsel.html src="/assets/blog/yazi-adi/1.jpg" alt="Kısa tarif" %}`. Fotoğraflar Unsplash'ten (lisansı ticari kullanıma izin verir); kaynak bağlantıları `_data/fotograflar.yml`'de. Sıkıntıyı dramatize eden (başını tutan, ağlayan kişi) ya da beden teşhir eden kareler seçme; sakin, gündelik, doğadan ve nesnelerden kareler sitenin tonuna uyuyor. Paylaşım görseli `reels-kapagi` becerisindeki yöntemle üretilir.

Otomatik olan (elle yapma): İçindekiler tablosu `##` başlıklarından üretilir, okuma süresi ve tarih hesaplanır, ilgili yazılar / blog listesi / sitemap güncellenir, S.S.S. `faq:` alanından oluşur. Yazı yayınlamak için commit + push yeterli.

**İleri tarihli yayın:** Dosya adındaki tarih ileride ise yazı o gün gelene kadar sitede görünmez (GitHub Pages `future: false`). `.github/workflows/haftalik-yayin.yml` her salı 09:00'da (Türkiye) Pages derlemesini yeniden başlatır; o haftaya kadar tarihi gelen yazılar böylece push gerekmeden yayına çıkar. Takvimdeki yazılar salı tarihli olmalı; başka bir gün çıkacaksa Actions → "Haftalık yayın" → Run workflow ile elle tetiklenir. Yerelde ileri tarihli yazıları görmek için `jekyll serve --future`.

### Uzmanlık alanı sayfası ekleme
`_alanlar/` içine `adres.md` (en kolayı mevcut bir dosyayı kopyalamak). Adres `_data/alanlar.yml`'deki `adres` ile aynı olmalı; sayfa eklenince ana sayfadaki kutu, menüdeki "Uzmanlık alanlarım" açılır listesi ve alt bilgideki liste kendiliğinden güncellenir. Adreslere "ankara" eklenmez; Ankara başlıkta ve metinde geçer.

```yaml
---
title: "Kaygı ve panik atak"                 # H1, kutudaki adla aynı
seo_title: "Kaygı ve Panik Atak Terapisi Ankara | Rümeysa Sağlamer"   # ≤ 65 karakter
no_suffix: true
description: "120–165 karakter"
alt_baslik: "Ankara Çankaya'da yüz yüze ve online, yetişkinlerle psikoterapi."   # başlık bandındaki yazar satırının 2. satırı
permalink: /kaygi-ve-panik-atak/
last_modified_at: 2026-12-01
cover: "/assets/blog/<yazi>/kapak.jpg"       # başlıktaki yuvarlak fotoğraf (blog fotoğrafları yeniden kullanılır)
cover_alt: "Fotoğrafın tarifi"
giris: "Başlık bandında, başlığın altında 2 sade cümle: konu ne, terapide ne yapılır."
belirtiler:                                  # 3 renkli kart; maddeler 2-4 kelime, cümle değil
  - baslik: "Bedeninizde"
    simge: beden                             # beden | zihin | davranis | duygu | iliski | is | gecmis
    maddeler: ["Çarpıntı ve nefes darlığı", "Kas gerginliği", "Ani gelen dalgalar"]
dongu_baslik: "Kaygı neden geri gelir?"
dongu_aciklama: "Tek cümle."
dongu_merkez: "Kaygı döngüsü"
dongu: ["Bir tetikleyici", "Kaygı yükselir", "Kaçınma ya da kontrol", "Kısa bir rahatlama", "Kaygı güçlenerek döner"]   # 4 ya da 5 adım
calisma:                                     # 3 blok, her biri tek cümle
  - baslik: "Tanımak"
    metin: "Tek cümle."
vurgu: "Fotoğraf üstünde tek büyük cümle."
vurgu_gorsel: "/assets/blog/<yazi>/3.jpg"    # sakin bir kare; sıkıntıyı dramatize eden fotoğraf seçme
faq:                                         # 3 soru
  - q: "Soru?"
    a: "Cevap."
yazilar: ["/kaygi-neden-tekrar-eder/"]       # "Bu konuda okuyabilecekleriniz" kartları (sırayla)
---
```

Sayfa kısa tutulur (görünen metin ~450 kelime); bilgilendirici "X nedir" içeriği blog yazılarına aittir. Alttaki bantlar (görüşme süreci, online ve yüz yüze, form, diğer alanlar) şablondan gelir, elle yazılmaz. Tasarım: metin ortalı, bantlar zemin rengi, çizgi ve fotoğrafla ayrılır. Sayfalarda ilaç ya da hekime yönlendirme önerisi yer almaz. Metinler Rümeysa'nın onayından geçmeden yayına alınmaz.

### Bir yazıyı taşıma / kaldırma
- **Taşıma:** yazının `permalink`'ini değiştir, eski adres için `layout: redirect` kullanan bir `r-*.html` dosyası ekle (`redirect_to` yeni adrese).
- **Kaldırma:** `_posts/` içindeki dosyayı sil. Ziyaretçi eski adrese girerse 404 görür.

## Yerelde önizleme

Zorunlu değil (GitHub Pages derler), ama değişikliği yayına vermeden görmek için kurulu:

```bash
bundle exec jekyll serve
```

Sonra `http://127.0.0.1:4000` adresini aç. Sunucu `--no-watch` ile başlatıldıysa
dosya değişikliğinden sonra yeniden başlatmak gerekir; `_config.yml` değişiklikleri
her hâlükârda yeniden başlatma ister.

Kurulum notları:
- **`Gemfile` repodadır.** Silme.
- `Gemfile.lock`, `vendor/`, `_site/`, `.bundle/` `.gitignore`'dadır.
  `Gemfile.lock` bilerek dışarıdadır: yereldeki eski Bundler (1.x) ile üretiliyor ve
  yayın ortamının daha yeni Ruby'siyle çakışabiliyor.
- Gem'ler proje içine kuruludur (`vendor/bundle`), sistem geneline değil.
- `Gemfile` içindeki `ffi`, `jekyll-sass-converter` ve `sassc` sabitleri **koşulludur**
  (`if RUBY_VERSION < "3.0"`). Yalnızca bu makinedeki eski sistem Ruby'si (2.6) için
  geçerlidir; yayın ortamı daha yeni Ruby kullandığı için orada güncel sürümler kurulur.

## GitHub Pages

- Yayın ayarı: depo → Settings → Pages. Kaynak `main` dalı, özel alan adı `rumeysasaglamer.com`, "Enforce HTTPS" açık.
- Özel alan adı kökteki `CNAME` dosyasından okunur; Settings'teki alan **o dosyayla aynı kalmalıdır**.
- GitHub Pages bir depo başına **tek** özel alan adı sunar. Bu yüzden eski alan adı ayrı bir depodan yönlendiriliyor.
- Derleme başarısız olursa: depo → Actions → `pages-build-deployment` çalışmasına bakılır.

## İçerik yazımı — dil ve ton kuralları

Bu bir ruh sağlığı sitesidir. Tüm ziyaretçiye dönük metinler (yazılar, sayfa metinleri, başlıklar, buton ve menü etiketleri, açıklamalar) aşağıdaki kurallara uymalıdır. Kod yorumları ve teknik dosyalar bu kuralın dışındadır.

### Dil
- Her ziyaretçiye dönük metin **Türkçe** yazılır. İngilizce terim, yer tutucu (`lorem ipsum`) veya çeviri kokan ifade bırakma.
- Türkçe imla ve noktalamaya dikkat et: `ş, ç, ğ, ı, İ, ö, ü` karakterleri doğru kullanılmalı. Başlıklarda ve cümle başlarında büyük "İ" (`İletişim`, `İlişkiler`).
- Sade, akıcı, gündelik ama özenli bir dil. Ağır akademik jargondan ve klinik soğukluktan kaçın; gerekiyorsa terimi açıkla.

### Ton — yargısız ve şefkatli
Yazar, örüntüleri **yargılamadan tanımaya** alan açan bir klinik psikologdur. Metin bu tonu korumalı:

- **Yargılama, etiketleme, patolojikleştirme yok.** Kişiyi ya da yaşadığını "yanlış / bozuk / hastalıklı / zayıf" gibi ifadelerle nitelendirme. "Sorunlu insanlar", "başarısızlık" gibi damgalayıcı dil kullanma.
- **Emir ve reçete değil, davet.** "Şunu yapmalısın", "yapmazsan..." yerine "birlikte bakabiliriz", "fark etmeye alan açar", "isterseniz" gibi davetkâr bir dil.
- **Kesin vaat ve garanti yok.** "Kesin çözer", "tamamen geçer", "X günde iyileşirsiniz" deme. Süreç kişiye göre değişir; belirsizliği dürüstçe ifade et (örn. "kişiye ve konuya göre değişir").
- **Korku, suçluluk ve aciliyet sömürüsü yok.** Kaygı yaratan, suçluluk bindiren veya "hemen şimdi" baskısı kuran satış dili kullanma.
- **Tıbbi/tanısal iddia yok.** Site tanı koymaz, tedavi garantisi vermez. Genel bilgi verir ve görüşmeye davet eder.
- **Kapsayıcı ve saygılı dil.** Okuyucuya saygıyla, çoğunlukla nazik "siz" hitabıyla seslen; sen/siz kullanımında mevcut yazılarla tutarlı ol.

Bir metnin tonundan emin değilsen, mevcut `_posts/` yazılarını referans al — istenen ses tonu oradadır. Yeni metni onların dili, ritmi ve şefkatli tavrıyla uyumlu yaz.

## Tasarım ilkeleri

Site, frontend-design rehberine göre şablon hissinden arındırıldı (Kasım 2026). Yeni sayfa ve bölüm eklerken:
- Başlık üstüne aralıklı BÜYÜK HARF etiket (eyebrow/kicker) koyma; yalnızca bilgi taşıyorsa (ör. yazı kategorisi) cümle düzeninde kullan.
- Buton ve bağlantı metninin sonuna ok ekleme; buton ne olacağını söylesin ("Ön görüşme talep edin", "Ön görüşme talebimi gönder").
- Bilgi satırlarında ara nokta (·) yerine boşluk ya da ayrı öğe kullan.
- Sıra olmayan içeriğe 01/02/03 numarası verme (Görüşme süreci adımları sıra olduğu için numaralı).
- Bölümlere kaydırınca belirme efekti ekleme. Kendiliğinden oynayan hareket yalnızca iki yerde: hero'nun açılışı ve ana sayfadaki süreç adımlarının bir kez kendiliğinden ilerleyişi (ziyaretçi dokununca durur, hareketi azaltma ayarında oynamaz). Yenisini ekleme.
- Gradyanlı başlıklar, hero ve renk paleti bilinçli tercih; koru.
- Uzmanlık alanı sayfalarının başlığı blog başlığından bilerek farklı: açık, alana özgü zemin (ana sayfadaki kutunun rengi, `_data/alanlar.yml` → `renk`), ortada kapak fotoğrafından yuvarlak bir taş ve ondan iki yana yayılan ince halkalar (yazıların üstünden geçmez); başlık düz koyu yeşil. Blog başlığını (`banner.html`) bu sayfalarda kullanma.
- Solukluk yaratma (Aralık 2026'da temizlendi): fotoğraflara `saturate()` gibi soldurma filtresi koyma; fotoğraf üstündeki yeşil katman yalnızca yazının arkasında koyu olsun. Koyu zeminde beyaz metin en az %88 opak. Okunması gereken metin `--ink`; `--ink-soft` yalnızca tarih, not, yardım metni gibi ikincil bilgide. Ayırıcı çizgiler `--line` (orman yeşilinin saydam hâli).

## Genel çalışma ilkeleri

- Bir sayfanın (ana sayfa, blog, iletişim, aydınlatma metni) içeriğini değiştirdiğinde front matter'ındaki `last_modified_at` tarihini güncelle. Site haritası tarihi buradan alır; her derlemede değişmez. Yazılarda da aynı alan "Güncellendi" tarihini gösterir.

- `_config.yml` tek doğruluk kaynağıdır; site bilgisini şablonlara elle gömmek yerine buradan oku.
- `r-*.html` yönlendirmelerini silme — eski adreslerden gelen ziyaretçiyi taşırlar.
- `CNAME` ve `Gemfile`'ı silme; `CNAME` olmadan alan adı, `Gemfile` olmadan derleme çalışmaz.
- Değişiklikleri yalnızca kullanıcı isteyince commit/push et.
