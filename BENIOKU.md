# Play Store sürümü – Yükleme rehberi

Bu klasör, "Dijital-Kuran-Risale-i Nur-Kapsamlı-Atıflı-Fihrist-Çalışması" uygulamasının claude.ai dışında, kendi başına çalışan sürümüdür (sürüm: fihrist-v58, 21 Aralık 2026).

İçinde claude.ai'deki uygulamanın bütün bölümleri var: sekmeler, Kur'ân, Taşlar (güncel Külliyat fihristi), Bağlı taşlar, Nur Kütüphanesi, Kitaplar, Felsefe, Videolar, Kelime Avı, Uygulamalar, Notlarım, yazı büyütme ve animasyonlar. claude.ai'de eklediğiniz videolar, linkler, vecizeler ve taş bağlantıları da dosya olarak içinde.

**Farklar:**
- Ekleme ve silme düğmeleri yok; bu sürümü herkes okuyucu olarak kullanır.
- "✦ Sor" bölümünde uygulama içi yapay zekâ yok. "Google'da ara" ve "Claude.ai'de sor" düğmeleri çalışır.
- İlk açılışta yaklaşık 38 MB indirilir; sonra uygulama internetsiz de çalışır. Bağlı taşların haritaları ve Felsefe PDF'leri açıldıkça kaydedilir.

---

## 1. Siteyi ücretsiz yayımlayın (GitHub Pages)

Klasörde 144 dosya var. Tarayıcıdan yükleme hem 100 dosya sınırına takılır hem de gizli `.well-known` klasörünü atlayabilir. Bu yüzden **GitHub Desktop** programını öneririm (ücretsiz, Windows'ta çalışır).

1. **github.com** adresinde ücretsiz hesap açın. Kullanıcı adınızı kısa ve kalıcı seçin, çünkü site adresiniz o olacak.
   Örnek kullanıcı adı: `nurfihrist` → site adresi: `https://nurfihrist.github.io`
2. Sağ üstteki **+** → **New repository**:
   - Repository name: tam olarak **`KULLANICIADINIZ.github.io`** (ör. `nurfihrist.github.io`).
     Play Store bağlantısı yalnız bu adla çalışır; başka ad verirseniz uygulamada adres çubuğu görünür.
   - **Public** seçin, başka bir şeye dokunmadan **Create repository**.
3. **desktop.github.com** adresinden GitHub Desktop'ı indirip kurun ve GitHub hesabınızla giriş yapın.
4. GitHub Desktop'ta **File → Clone repository** → `KULLANICIADINIZ.github.io` → **Clone**.
   Bilgisayarınızda (genelde `Belgeler\GitHub\KULLANICIADINIZ.github.io`) boş bir klasör oluşur.
5. Bu zip'in **içindeki** bütün dosya ve klasörleri o boş klasöre kopyalayın.
   `.well-known` klasörü ve `.nojekyll` dosyası da dahil olmalı; klasörde `index.html` doğrudan en üstte durmalı.
6. GitHub Desktop'a dönün. Sol altta "Summary" kutusuna `İlk yükleme` yazın → **Commit to main** → **Push origin**.
7. github.com'da deponuzu açın → **Settings → Pages** → Source: **Deploy from a branch**, Branch: **main** / **(root)** → **Save**.
8. 2–5 dakika sonra uygulama `https://KULLANICIADINIZ.github.io` adresinde açılır.
   Telefonda Chrome ile açıp menüden **"Ana ekrana ekle"** derseniz hemen bir uygulama gibi kullanabilirsiniz. iPhone'da aynısı Safari'de **Paylaş → Ana Ekrana Ekle** ile olur.

**Link önizlemesi için (isteğe bağlı):** `index.html` dosyasında `og:image` satırındaki `thumb.jpg` yerine tam adresi yazın: `https://KULLANICIADINIZ.github.io/thumb.jpg`. WhatsApp önizleme resmini yalnız tam adresten alır.

---

## 2. Android paketi oluşturun (PWABuilder)

1. **www.pwabuilder.com** adresine gidin, sitenizin adresini yazın → **Start**.
2. **Package for stores → Android → Generate Package**. Doldurulacaklar:
   - **Package ID:** ör. `io.github.nurfihrist.fihrist`. Bir kez seçilir, sonra değiştirilemez.
   - **App name:** `Kur'ân – Risale-i Nur Fihrist` (en fazla 30 harf)
   - **Launcher name:** `Kur'ân Fihrist`
   - Diğer ayarlar olduğu gibi kalabilir.
3. İnen zip'in içinde şunlar var:
   - `.aab` dosyası: Play Store'a yüklenecek paket.
   - `signing.keystore` ve `signing-key-info.txt`: imza anahtarı ve şifreleri.
     **Bunları kaybetmeyin.** USB belleğe ve e-postanıza yedekleyin; her güncellemede gerekir.
   - `assetlinks.json` (4. adımda kullanılacak).

---

## 3. Google Play Console

1. **play.google.com/console** → geliştirici hesabı açın: bir kerelik 25 $, kimlik doğrulaması yapılır.
   Hesap türü olarak "Kişisel" seçebilirsiniz.
2. **Uygulama oluştur** → ad, dil (Türkçe – tr-TR), "Uygulama", "Ücretsiz".
3. **Mağaza girişi:**
   - kısa ve uzun açıklama (`MAGAZA_METINLERI.md`),
   - simge 512×512 (`icons/icon-512.png`),
   - tanıtım görseli 1024×500,
   - en az 2 telefon ekran görüntüsü,
   - gizlilik politikası adresi: `https://KULLANICIADINIZ.github.io/gizlilik.html`
     (önce `gizlilik.html` dosyasının en altına e-posta adresinizi yazın).
4. **Uygulama içeriği** bölümü:
   - Veri güvenliği: "Veri toplanmıyor / paylaşılmıyor"
   - Reklam: "Hayır"
   - İçerik derecelendirmesi anketi
   - Hedef kitle: 13 yaş ve üstü

---

## 4. Site ile paketi bağlayın (adres çubuğunu kaldırır)

1. Play Console → **Test ve yayınla → Kurulum → Uygulama imzalama** sayfasında, "Uygulama imzalama anahtarı sertifikası" altındaki **SHA-256** parmak izini kopyalayın.
2. `.well-known/assetlinks.json` dosyasını Not Defteri ile açın:
   - `BURAYA_PAKET_ADI` yerine Package ID'yi yazın,
   - `BURAYA_PLAY_CONSOLE_IMZA_PARMAK_IZI` yerine kopyaladığınız parmak izini yazın.
   - PWABuilder'ın verdiği `assetlinks.json` içindeki parmak izini de virgülle ikinci olarak ekleyebilirsiniz:
     `["AA:BB:…", "CC:DD:…"]`
3. GitHub Desktop → Commit → Push.

---

## 5. Kapalı test (yeni kişisel hesaplarda zorunlu)

- **Test → Kapalı test** → `.aab` dosyasını yükleyin → test kullanıcılarının **Gmail** adreslerini ekleyin (en az 12, güvenli olsun diye 15–20).
- Her testçi size verilen **katılma bağlantısını** açıp "Test kullanıcısı ol" demeli ve uygulamayı **Play Store'dan** yüklemeli.
- **14 gün kesintisiz** testte kalmalılar ve arada uygulamayı açmalılar.
- Test sırasında yeni paket yüklemeyin. Düzeltmeleri onaydan sonra yaparsınız.
- 14 gün dolunca **Üretim → Üretime erişim başvurusu**. Google birkaç gün içinde inceler.

---

## İçeriği güncellemek (yeni paket gerekmez)

**En kolayı:** claude.ai'deki uygulamada değişiklik yaptıktan sonra Claude'a **"Play Store paketini güncelle"** deyin. Yeni bir zip alırsınız. Dosyaları klasörünüzdekilerin üstüne kopyalayın → GitHub Desktop → Commit → Push. Telefonlar uygulamayı bir sonraki açışta yeni içeriği alır.

**Elle:** videolar, linkler ve vecizeler `data/` klasöründeki şu dosyalardadır; değişiklikler internete bağlanınca herkese yansır:
- `videos.json`
- `kutuphane-db.json`
- `vecizeler.json`
- `uygulamalar.json`
- `konupay.json`
- `taslink.json`

Başka dosya değişirse `sw.js` dosyasının 2. satırındaki sürümü bir artırın (`fihrist-v58` → `fihrist-v46`).

Play Store'a yeni `.aab` yüklemek yalnız uygulamanın adı, simgesi veya Package ayarları değişince gerekir.
