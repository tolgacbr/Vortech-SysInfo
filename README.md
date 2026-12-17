<div align="center">
  <img src="images/vortech.png" width="94" alt="Vortech SysInfo">
  <h1>Vortech SysInfo</h1>
  <p>Mac’inizin donanımını, ağ bağlantılarını ve kurulu uygulama sürümlerini tek pencerede inceleyin.<br>İhtiyacınız olan bilgileri seçip JSON veya CSV olarak kaydedin.</p>
  <p><strong><a href="https://github.com/tolgacbr/Vortech-SysInfo/releases/latest/download/Vortech-SysInfo.dmg">macOS için ücretsiz indir (.dmg)</a></strong> &nbsp; · &nbsp; <a href="https://github.com/tolgacbr/Vortech-SysInfo/releases">Tüm sürümler</a> &nbsp; · &nbsp; <a href="#kurulum">Kurulum</a></p>
  <p>macOS 14 Sonoma ve üzeri &nbsp; · &nbsp; Apple Silicon ve Intel &nbsp; · &nbsp; Türkçe arayüz</p>
</div>

![Genel Bakış ekranında macOS sürümü, işlemci ve grafik çekirdekleri, bellek, depolama, ağ ve uygulama sayısı](images/overview.png)

*Görseller uygulamanın gerçek arayüzünden örnek verilerle alınmıştır. Cihaz adları, adresler ve uygulama listesi temsilidir.*

## Hangi Mac’lerde çalışır?

| Gereksinim | Destek |
| --- | --- |
| İşletim sistemi | En az macOS 14 Sonoma gerekir. macOS 15 Sequoia ve macOS 26 Tahoe da bu gereksinimi karşılar. |
| İşlemci | Apple Silicon (M serisi) ve Intel (x86_64) için tek bir Universal paket. |
| Eski sürümler | macOS 13 Ventura ve öncesi desteklenmez. |

Sürüm 1.5.0, macOS 15.7’de Apple Silicon üzerinde sınandı. Intel derlemesi aynı Mac’te Rosetta ile çalıştırıldı. Fiziksel Intel Mac’lerde ve diğer macOS sürümlerinde ayrıca test yapılmadı.

## Ekranlar ve özellikler

Görselleri tam boy açmak için üzerlerine tıklayın.

| Donanım | Depolama |
| --- | --- |
| [![İşlemci, bellek, grafik ve cihaz kimliği](images/hardware.png)](images/hardware.png) | [![Fiziksel disk ve APFS birimlerinin kapasite çubukları](images/storage.png)](images/storage.png) |
| Performans ve verimlilik çekirdeklerini, GPU bilgilerini, RAM türünü ve ekran çözünürlüğünü inceleyin. Seri numarası siz gösterene kadar gizli kalır. | Fiziksel diskleri ve bağlı birimleri görün. APFS birimlerinin paylaştığı boş alanı, her birimin kullandığı alanı ve şifreleme durumunu ayrı ayrı okuyun. |
| **Ağ** | **Uygulamalar** |
| [![Ağ kimliği ve etkin Wi-Fi bağlantısı](images/network.png)](images/network.png) | [![Uygulama adı, sürüm, derleme, mimari ve konum tablosu](images/applications.png)](images/applications.png) |
| Bilgisayar adını, yerel ağ adını, IPv4 ve IPv6 adreslerini, MAC adresini, ağ geçidini ve DNS sunucularını görün. Bir adresi yanındaki düğmeyle kopyalayın. | Ad, sürüm veya paket kimliğiyle arayın. Derleme numarasına ve mimariye göre sıralayın. Ek klasörleri tarayın ve seçili uygulamayı Finder’da gösterin. |

macOS ile gelen uygulamalar başlangıçta gizlidir. Listeye eklemek için **Sistem uygulamaları** seçeneğini açın. Bazı donanım alanları Mac modeline ve macOS’un sağladığı bilgilere göre değişebilir.

## Rapor hazırlama

**Dışa Aktar** düğmesiyle tüm envanteri veya tek bir bölümü seçin. Örneğin yalnızca belirli bir yazılımın kurulu kopyalarını raporlamak için Uygulamalar’da arama yapın ve **Filtrelenen uygulamalar** seçeneğini işaretleyin.

- **JSON** ile iç içe yapıyı önizleyin, panoya kopyalayın veya tek dosya olarak kaydedin.
- **CSV** ile seçili tabloyu ya da tüm raporu ayrı tablolardan oluşan bir klasöre kaydedin.

![Dışa Aktar penceresinde donanım raporunun JSON önizlemesi](images/export.png)

**Gizlilik** — Envanter Mac’inizde hazırlanır. Cihaz adları, seri numarası, IP ve MAC adresleri, DNS bilgileri ve tam dosya yolları varsayılan olarak gizlenir. Uygulama adları ve sürümleri raporda yer alabilir. Paylaşmadan önce önizlemeyi kontrol edin.

## Kurulum

1. [Son sürümün DMG dosyasını indirin](https://github.com/tolgacbr/Vortech-SysInfo/releases/latest/download/Vortech-SysInfo.dmg).
2. DMG’yi açın ve **Vortech SysInfo** simgesini **Uygulamalar** klasörüne sürükleyin.
3. Uygulamayı bu klasörden başlatın.

> [!IMPORTANT]
> 1.5.0 sürümünde Apple Developer ID imzası ve Apple noter onayı bulunmuyor. macOS ilk açılışı engelleyebilir. [Apple’ın güvenli uygulama açma rehberini inceleyin.](https://support.apple.com/tr-tr/102445)

## Güncellemeler

1.5.0’dan önceki bir sürümü kullanıyorsanız geçiş için güncel DMG’yi bir kez elle kurun. Uygulama açılışta ve açık kaldığı sürece günlük olarak GitHub Releases üzerinden yeni sürümleri denetler. Güncelleme akışının ve indirilen paketin imzası Sparkle ile doğrulanır. Envanteriniz GitHub’a gönderilmez.

Sol alttaki **Güncellemeler** bölümünden otomatik denetimi ve otomatik kurulumu ayrı ayrı yönetebilir veya **Şimdi Denetle** ile elle kontrol edebilirsiniz.

## Kısayollar

| İşlem | Kısayol |
| --- | --- |
| Envanteri yenile | <kbd>⌘</kbd> + <kbd>R</kbd> |
| Kenar çubuğunu gizle veya göster | <kbd>⌃</kbd> + <kbd>⌘</kbd> + <kbd>S</kbd> |
| Genel Bakış’a dön | Sol üstteki Vortech logosuna tıklayın. |
