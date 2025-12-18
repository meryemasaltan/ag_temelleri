## AĞ TEMELLERİ KAVRAMLARI 

## Network (Ağ) Nedir?
 Birden fazla cihazın veri alışverişi yapabilmmesi için oluşturulan yapıdır.
 Amaç: Kaynak paylaşımı, iletişim, hızlı veri aktarımı.

## Node & Host
 Node: Ağa bağlı her cihaz.
 Host: IP adresi alıp iletişim kurabilen cihaz. (Bilgisayar,telefon,sunucu)
 
## IP Adresi (IPv4 / IPv6 )
 Cihazların ağdaki kimliğidir
 IPv4: 32 bit (192.168.1.5 )
 IPv6: 128 bit ( daha uzun adresler ) 
 
## MAC adresi
 Cihazın ağ kartının fabrika çıkış kimliğidir. Değişmez, fiziksel adrestir.
 Örnek: 00:1A:2B:3C:4D:5E
 
## Subnet Mask
 Bir IP adresinin hangi ağda oldugunu anlamak için kuallanılır.
 Örnek: 255.255.255.0
 
## Gateway
 Bir cihazın dış dünyaya çıkmasını sağlayan kapı.
 Genelde modem veya router'dır.
 
## DNS (Domain Name System )
 Alan adlarını IP'ye çevirir. 
 Örnek: 
 google.com > 142.250.187.14
 
## DHPC ( Dynamic Host Configuration Protocol ) 
 IP, DNS, Gateway gibi ayarları cihazlara otomatik dağıtan servis.
 
## Router 
 Farklı ağları birbirine bağlayan cihaz.( Evdeki modem + router birleşimi)
 
## Switch
 Aynı ağ içinde cihazların birbirine verimli şekilde veri göndermesini sağlar.
 
## Hub
 Eskimiş cihaz. Tüm veriyi herkese gönderir, güvensiz ve yavaştır.
 
## LAN-WAN-MAN
 LAN: Ev/ofis içi küçük ağ.
 WAN: İnternet gibi büyük ağ.
 MAN: Şehir çapında ağ.
 
## Packet (Paket)
 Verinin ağ üzerinde küçük parçalara bölünmüş halidir.
 
## Port
 Bir cihazda çalışan uygulamaların iletişim kapıları
 Örnek:
 80  > HTTP
 443 > HTTPS
 22  > SSH
 3306> MySQL
 
##TCP vs UDP
 TCP: Bağlantı kontrollü, güvenilir (web, e-posta)
 UDP: Hızlı, kontrolsüz ( video, oyun, canlı yayın)
 
## OSI Modeli ( 7 katman )
 Ağ iletişimini açıklayan 7 basamaklı Model
 1. Physical
 2. Data Link
 3. Network
 4. Transport
 5. Session
 6. Presentation
 7. Application
 
## Firewall
 Ağ trafiğini kontrol eden güvenlik duvarı
 
## VPN 
 Uzak bir ağa güvenli ve şifreli bağlantı kurar.
 
## NAT ( Network Address Translation )
 Özel IP'leri internete çıkarken tek bir public IP'ye çeviren mekanizma.
 
## Public IP - Private IP
 Public IP: İnternete açık adres.
 Private IP: Ev/ofis içi adres.
 Örnek private IP aralıkları:
 192.168.x.x , 10.x.x.x , 172.16-31.x.x
 
## Paket Yapısı Nedir ve Nasıl Çalışır?
 Ağda gönderilen her veri tek parça halinde gitmez. Bunun yerine veri hem hızlı 
 hem de güvenli iletişim sağlamak için küçük parçalara bölünür. Bu parçalara Packet denir.
 Bir paketin içinde 3 temel bölüm vardır.
 
 #1-Header(Başlık)
 Paketin adres ve taşıma bilgisi kısmıdır.
 Header'ın içinde şunlar bulunur:
 Kaynak IP
 Hedef IP
 Kaynak Port
 Hedef Port
 Paket sırası/numarası
 Protokol türü ( TCP/UDP )
 TTL ( Time To Live - Zaman Aşımı )
 Kontrol bitleri ve hata tespit bilgileri 
 Bu bilgiler sayesinde paket nereden nereye gideceğini, nasıl aktarılacağını, hata olup olmadığını bilir. 
 
 #2-Payload ( Veri ) 
 Asıl taşınan içeriktir.
 Örneğin;
 Mesajın bir kısmı,
 bir web sayfasının HTML kod parçası,
 bir resmin bir bölümünün baytları.
 
 #3-Trailer ( Kuyruk ) 
 Paketin sonuna eklenen kontrol bölümüdür. 
 En çok kullanılan bilgi **CRC ( hata kontrol kodu )**dur.
 
## Paket Nasıl Çalışır ?
 1-Veri gönderici tarafta paketlere bölünür.
 2-Her paket birer header+payload+trailer alır.
 3-Paketler ağ üzerinden farklı yollardan bile gidebilir.
 4-Alıcı taraf paketleri numaralarına göre birleştirir.
 5-Hatalı paket varsa yeniden istenir. ( TCP'de )
 Bu mekanizma sayesinde;
 veriler daha hızlı gider,
 ağ tıkanmaz,
 hatalı paketlerde yeniden gönderim yapılır,
 büyük dosyalar bile güvenli aktarılır.
 
## Ping, Traceroute, Nslookup Nedir Ne İşe Yarar ?
 Bu üç komut ağ bağlantılarını test etmek ve problemlerin nerede oldugunu anlamak için kuallanılır.
 
# Ping Nedir Ne İşe Yarar?
 Ping bir cihazın başka bir cihaza ulaşıp ulaşmadıgını test eden komuttur.
 Çalışma Mantıgı;
 -ICMP Echo Request paketi gönderir.
 -Hedef cihaz cevap verirse Echo Reply döner.
 Ping ile ;
 İnternet var mı?
 Bir sunucu ulaşılabilir mi?
 Gecikme ( latency/ ms ) kaç?
 Paket kaybı var mı?
 Örnek Kullanım;
  **  ping google.com  ** ( ping başarısızsa );
  DNS hatası,
  Ağ kablosu,
  IP yapılandırması,
  Firewall engeli gibi problemler olabilir. 
  
# Traceroute ( Windows: tracert )
 Paketin bir hedefe girerken geçtiği tüm router'ları tek tek gösterir. 
 Ping sadece "ulaştı/ulaşmadı" der.
 Traceroute ise "nerede takılıyor?" sorusuna cevap verir. 
 Çalışma Mantıgı;
 -TTL değerini 1'den başlayarak artırır.
 -Her router TTL'i düşürür ve sıfırlanınca cevap gönderir.
 -Böylece bütün hop'lar ( sıçrama noktaları ) ortaya çıkar.
 Örenk Kullanım;
  ** tracert google.com //Windows **
  ** traceroute google.com // Linux-Mac **
  Kulanım Alanları;
  Ağ tıkanıklığı tespiti.
  Paket hangi ülkelerden/geçitlerden geçtiğini görmek.
  Hangi router'ın arıza yaptıgını bulmak.
 
# Nslookup Nedir Ne İşe Yarar ?
 DNS ile ilgili sorgulama yapmak için kullanılan bir araçtır. 
 Bir alan adının arkasındaki IP adresini bulur.
 Örnek:
 ** nslookup google.com **
 Ayrıca ;
 DNS kayıt türlerini görebilirsin ( A, MX, CNAME, TXT... )
 DNS sunucusunun çalışıp çalışmadıgını test edebilirsin 
 Domain'in hangi IP 'ye yönlendirildiğini inceleyebilirsin.
 Örneğin;
 ** 
  nslookup 
  > set type=MX
  >microsoft.com  
 **
 Bu da microsoft.com'un e-posta sunucularını verir. 
 
  
 
 
 