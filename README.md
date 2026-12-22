# Bersha LiveOps — Windows uygulaması (güncellemeler)

Bu depo yalnızca **Bersha LiveOps** yönetim uygulamasının Windows kurulum dosyalarını yayınlar.
Kaynak kod burada değildir; sürümler `bershagames/bersha-liveops` deposunun CI'ı tarafından otomatik eklenir.

- Uygulama açılışta ve 4 saatte bir buradaki son sürümü kontrol eder (`latest.yml`).
- Yeni sürüm varsa kenar menüde **⬆️ Güncelle** çıkar; indirilen dosyanın SHA-512 özeti doğrulanır,
  **🔄 Yeniden başlat ve kur** ile kurulur. Yönetici onaylamadan hiçbir şey kurulmaz.
- Kurulum dosyasında gizli bilgi yoktur. Panele yalnızca sunucu sahibinin davet ettiği kişiler, kendi
  bilgisayarlarına bağlı hesaplarıyla girebilir.

Bu depoya elle dosya eklemeyin: sürümler yalnızca CI ile yayınlanır.
