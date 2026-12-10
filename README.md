# Proje Yazarı: Yağız Mutlu
# Uygulamanın Adı: Akilli-Guvenlik-Kapisi-Ve-Veri-Standardizasyonu
## Uygulamanın Süresi: 20 dakika
## Problem Tanımı: Kod-Asistan projesine, kurumsal bir AR-GE merkezinin girişinde çalışacak Akıllı Güvenlik Kapısı kontrol modülü tasarlanacaktır. Sistem, personelden dinamik olarak Rol ve Güvenlik Derecesi şeklinde talep edecektir. Kullanıcıların yapabileceği olası yazım hatalarına (örneğin YÖNETİCİ, yonetici, Yonetici vb.) karşı güvenli geçiş için sistemin şu kuralları işletmesi gerekir: • Kullanıcının gireceği rol bilgisi standart küçük harfe dönüştürülmelidir. • Eğer kullanıcının rolü yonetici ise güvenlik derecesine bakılmaksızın ekrana "Erişim izni verildi. Hoş Geldiniz Sayın Yönetici." basılmalıdır. • Eğer kullanıcının rolü personel ise sistem iç içe bir kontrolle güvenlik derecesini sorgulamalıdır. Güvenlik derecesi 3 veya daha yüksekse "Erişim izni verildi. Laboratuvar alanına geçebilirsiniz.", 3’ten küçükse "Erişim engellendi. Yetersiz güvenlik derecesi!" uyarısı vermelidir. • Eğer bu iki rol dışında geçersiz bir veri girilirse sistem "Hatalı rol tanımlaması! Güvenlik protokolü devreye girdi." çıktısını üretmelidir.

kullaniciTuru=input("Kullanıcı türünü giriniz (Yönetici/Personel)")
guvenlikDerecesi=int(input("Lütfen güvenlik derecenizi giriniz"))
temiz_rol=kullaniciTuru.lower();
if temiz_rol=="yönetici":
    print("Erişim izni verildi. Hoş Geldiniz Sayın Yönetici.")
elif temiz_rol=="personel":
    if guvenlikDerecesi>=3:
        print("Erişim izni verildi. Laboratuvar alanına geçebilirsiniz.")
    else:
        print("Erişim engellendi. Yetersiz güvenlik derecesi!")
else:
    print("Hatalı rol tanımlaması! Güvenlik protokolü devreye girdi.")
