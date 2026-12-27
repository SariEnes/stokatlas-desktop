# Stok Atlas masaüstü uygulaması

Stok Atlas'ın, bilgisayarınızdaki tedarikçi **masaüstü programlarında** (ör. Atlas Otomotiv) arama yapabilmesini
sağlayan küçük Windows uygulaması. Girişi bilgisayardaki programından yapılan tedarikçilerde (ör. Oylum, Altay) kapanan
oturumu da kendiliğinden açar. Diğer web tedarikçileri için gerekmez.

Bu depo yalnızca kurulum dosyasını içerir.

## Kurulum

1. **[StokAtlas-Kurulum.exe'yi indirin](https://github.com/SariEnes/stokatlas-desktop/releases/latest/download/StokAtlas-Kurulum.exe)**
   (Windows 10/11, 64 bit; yaklaşık 80 MB).
2. İndirilen dosyayı açın.
   - Windows **"Windows bilgisayarınızı korudu"** uyarısı gösterirse: **Ek bilgi** → **Yine de çalıştır**.
     (Uygulama henüz imzalı değildir; bu uyarı bu yüzden çıkar.)
   - Tarayıcı indirmeyi "yaygın olarak indirilmeyen dosya" diye tutarsa: indirmelerde dosyanın yanındaki menüden **Sakla**.
3. "Kurulsun mu?" sorusuna **Evet** deyin. Yönetici izni gerekmez; uygulama yalnızca sizin kullanıcınıza kurulur.
4. Stok Atlas sayfasını yenileyin (F5). **Tedarikçi siteleri** menüsünde masaüstü tedarikçisini (🖥 Masaüstü) ekleyin
   ve **İzin ver**'e basın. Chrome'un "uyumlu yerel uygulamalarla iletişim kurma" iznini onaylayın.
5. Tedarikçinin masaüstü programını açıp giriş yapın. Artık Stok Atlas'ta arama yapabilirsiniz.

## Güncelleme

Uygulama kendini **otomatik** günceller: Stok Atlas onu kullandığında (en fazla 6 saatte bir) yeni sürüm olup
olmadığına bakar, varsa indirip doğrular ve sessizce kurar; bir sonraki aramada yeni sürüm çalışır. Sizin bir şey
yapmanız gerekmez.

0.2.0'dan eski bir sürüm kuruluysa bir kez elle güncelleyin: yeni sürümü yukarıdaki gibi indirip açın,
"güncellensin mi?" sorusuna **Evet** deyin. Sonrası otomatiktir.

## Kaldırma

**Ayarlar → Uygulamalar → Yüklü uygulamalar → Stok Atlas masaüstü uygulaması → Kaldır.**

## Ne yapar, ne yapmaz

- Yalnızca Stok Atlas Chrome eklentisi istediğinde çalışır; arka planda sürekli açık kalmaz, pencere açmaz.
- Aramayı tedarikçinin kendi programında yapar. Oturum kapalıysa programı açar ve programın kendi “Giriş” düğmesine
  basar; şifreniz o programda kayıtlı olmalıdır. Şifrenizi okumaz, yazmaz, saklamaz, hiçbir yere göndermez.
- İnternete yalnızca güncelleme için bağlanır: bu depodan sürüm bilgisini okur ve yeni sürümü indirir. Arama,
  ürün veya kullanıcı bilgisi göndermez. İndirilen sürüm, Stok Atlas'ın imzası ve SHA-256 özeti doğrulanmadan kurulmaz.
- Arama sırasında panoyu kısa süre kullanır ve sonra eski içeriğini geri koyar.
- Dosyanın doğruluğu: her sürümün yanında `StokAtlas-Kurulum.exe.sha256` vardır
  (PowerShell: `Get-FileHash StokAtlas-Kurulum.exe`).
