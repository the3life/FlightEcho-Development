***4.0.0-dev.1815***

🚀 Yeni Özellikler ve İyileştirmeler

🎧 Boris Audio Works Entegrasyonu
* Boris Audio Works için uyumluluk güncellemeleri ve platforma özel uyarlamalar eklendi.
* Ses alt sistemi stabilitesi ve senkronizasyonu geliştirildi.

📒 Uçuş Kayıt Sistemi Yenilemesi
* Uçuş kayıt altyapısı performans ve ölçeklenebilirlik açısından tamamen yeniden tasarlandı.
* Yeni bir uçuş kayıt dosya formatı eklendi.
* Tüm uçuş kayıtları artık ayrı dosyalar yerine tek bir optimize veritabanı dosyasında saklanıyor.
* Uçuş kayıtları, tamamı belleğe yüklenmeden anında açılabilir hale getirildi.
* Büyük kayıtlar için yükleme süreleri önemli ölçüde azaltıldı.
* Veri bütünlüğü ve uzun vadeli depolama güvenilirliği artırıldı.

⚡ Replay Performans İyileştirmeleri
* Neredeyse anlık kayıt erişimi ve akıcı oynatma performansı sağlamak amacıyla gelişmiş bir Read-Ahead Windowed Streaming Cache mimarisi uygulandı (L0, L1 ve L2 önbellek katmanları ile desteklenmektedir).
* Kayıtlar içinde daha hızlı arama ve gezinme imkânı sağlandı.
* Replay sırasında bellek kullanımı azaltıldı.
* Özellikle uzun uçuşlarda oynatma akıcılığı artırıldı.
* Genel replay tepkiselliği ve stabilitesi geliştirildi.

🎨 Kullanıcı Arayüzü İyileştirmeleri
* Kullanıcı arayüzü bileşenleri modernize edildi ve iyileştirildi.
* Navigasyon ve iş akışı tutarlılığı artırıldı.
* Birden fazla ekranda okunabilirlik geliştirildi.
* Pencere yerleşimleri ve görsel geri bildirimler optimize edildi.
* Genel kullanım kolaylığı ve erişilebilirlik iyileştirildi.

🔧 Genel İyileştirmeler
* Uygulama genelinde performans optimizasyonları yapıldı.
* Başlangıç süresi azaltıldı.
* Kaynak yönetimi ve arka plan işlemleri geliştirildi.
* Birçok hata giderildi ve stabilite artırıldı.
* Gelecek özellikler için kod tabanı yeniden düzenlendi.

🐛 Hata Düzeltmeleri
* Uçuş kayıt oynatma ile ilgili çeşitli sorunlar giderildi.
* Küçük UI tutarsızlıkları düzeltildi.
* Kayıt güvenilirliğini etkileyebilecek uç durumlar çözüldü.
* Hata yönetimi ve kurtarma mekanizmaları geliştirildi.