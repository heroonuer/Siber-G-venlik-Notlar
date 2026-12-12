# Lab 2: Hub ve Switch Karşılaştırması

## Amaç
Bu labda amacım switch ile hub arasındaki farkı göstermekti. Bunun için biri hub,
diğeri switch kullanan iki ayrı ağ kurdum ve her iki ağda da KURBAN 1
bilgisayarından KURBAN 2 bilgisayarına ping attım. Ping paketinin ağdaki diğer
bilgisayarlara, özellikle de SALDIRGAN adlı bilgisayara ulaşıp ulaşmadığını
inceleyerek hub'ın neden güvenlik açısından sorunlu olduğunu görmek istedim.

## Topoloji

| Ağ | Cihaz | PC'ler | IP aralığı |
|---|---|---|---|
| Hub ağı | Hub-PT | KURBAN 1, SALDIRGAN, KURBAN 2 | 192.168.1.0/24 |
| Switch ağı | 2960 | KURBAN-1S, SALDIRGAN S, KURBAN-2S | 192.168.2.0/24 |

Her iki ağda da KURBAN 1, KURBAN 2'ye ping attı. Simülasyonda yalnızca ICMP filtresi açıktı.

## Hub ağında ne oldu?

![Hub paketi Saldırgan'a da gönderdi](lab02-hub-saldirgan.png.png)

*KURBAN 1'den KURBAN 2'ye giden ping paketi SALDIRGAN'a da ulaştı.
Hedef MAC adresi (0009.7CC7.D744) KURBAN 2'ye ait.*

Hub ağında ping paketi, hiç alakası olmasa dahi ağdaki tüm cihazlara gitti.
Çünkü hub Layer 1 cihazıdır, MAC adresine bakmaz ve gelen veriyi tüm portlarına
gönderir.

SALDIRGAN paketi aldı ama normal bir bilgisayar gibi davranarak attı. Çünkü
paketin hedef MAC adresi kendisine değil KURBAN 2'ye aitti. Packet Tracer'daki
açıklama da bunu söylüyordu: "Çerçevenin hedef MAC adresi bu bilgisayarın MAC
adresiyle eşleşmiyor, bu yüzden çerçeve atıldı."

Packet Tracer'daki "In Layers" bölümünde sadece Layer 1 ve Layer 2 doluydu.
SALDIRGAN paketi Layer 2'de, MAC adresine bakar bakmaz attı. Paket atıldığı için
Layer 3 ve üstüne hiç çıkmadı, yani bilgisayarın işletim sistemine ulaşmadı.

## Switch ağında ne oldu?

![1. Ping isteği sadece KURBAN-2S'e iletildi](lab02-switch-1-istek.png.png)

*1. Switch ping isteğini yalnızca KURBAN-2S'in portuna gönderdi.*

![2. Cevap switch'te](lab02-switch-2-cevap.png.png)

*2. KURBAN-2S'in cevabı switch'e geldi.*

![3. Cevap sadece KURBAN-1S'e teslim edildi](lab02-switch-3-teslim.png.png)

*3. Switch cevabı yalnızca KURBAN-1S'in portuna gönderdi.*

Switch ağında SALDIRGAN S hiçbir şey görmedi. Üç görüntünün hiçbirinde onun
üzerinde zarf yok. Switch ping isteğini yalnızca KURBAN-2S'e, cevabı da
yalnızca KURBAN-1S'e gönderdi.

Switch paketi nereye göndereceğini MAC tablosu sayesinde bildi:
1. KURBAN-1S, kendi ARP tablosuna bakarak KURBAN-2S'in MAC adresini buldu ve
   pakete hedef MAC adresi olarak bunu yazdı.
2. Switch paketin hedef MAC adresine baktı, MAC tablosunda bu adresin hangi
   portta olduğunu buldu ve paketi sadece o porta gönderdi.

Switch IP adresine bakmaz, yalnızca MAC adreslerini kullanır. İki tablo da
simülasyondan önce Realtime modda attığım ping sırasında dolmuştu. Bu yüzden
flooding olmadı.

## Karşılaştığım sorun

Switch ağında KURBAN-1S'den KURBAN-2S'e ilk ping attığımda paket
bilgisayardan hiç çıkmadı ve KURBAN-1S'in üzerinde kırmızı çarpılı bir zarf
belirdi. Zarfa tıkladığımda şu mesaj yazıyordu:

> The ARP request times out. The ARP process drops this buffered packet.

**Ne oldu?** KURBAN-1S, ping paketini göndermeden önce KURBAN-2S'in MAC
adresini öğrenmek için bir ARP sorgusu gönderdi ("192.168.2.12 kimin?") ve ping
paketini beklemeye aldı. Bu sorguya kimse cevap vermediği için ARP zaman
aşımına uğradı ve bekleyen ping paketi atıldı.

**Sebebi neydi?** KURBAN-2S'in IP adresi yanlış girilmişti. ARP sorgusu
KURBAN-2S'e ulaştı ama sorulan IP adresi kendisine ait olmadığı için cevap
vermedi.

**Nasıl çözdüm?** KURBAN-2S'in IP adresini 192.168.2.12 olarak düzelttim.
Sonra Realtime modda ping atıp çalıştığını gördüm ve simülasyonu tekrarladım.

**Öğrendiğim:** Aynı ağdaki bir cihaza paket göndermek için önce ARP ile MAC
adresinin öğrenilmesi gerekir. ARP başarısız olursa paket hiç yola çıkmaz.

## Hub neden kullanılmayı bıraktı?

### Güvenlik
Hub ağında trafik SALDIRGAN'a kendiliğinden geldi, bir şey yapmasına gerek
kalmadı. Packet Tracer'daki SALDIRGAN paketi attı, ama gerçek bir saldırgan
ağ kartını promiscuous mode'a alıp Wireshark ile bu paketlerin hepsini
okuyabilir. Trafik şifrelenmemişse gönderilen şifreler ve mesajlar da
görünür. Switch ağında ise SALDIRGAN S'in aynı trafiği görebilmesi için
MAC flooding veya ARP spoofing gibi bir saldırı yapması gerekir.

### Performans
Hub'a bağlı bütün cihazlar tek bir collision domain'dedir ve half-duplex
çalışır. Cihaz sayısı arttıkça çarpışmalar artar ve ağ yavaşlar. Switch'te
ise her port ayrı bir collision domain'dir ve full-duplex çalışır.

## Öğrendiklerim
- Hub gelen veriyi tüm portlara gönderir, switch ise sadece hedefin portuna.
- Hub ağında bir saldırgan hiçbir şey yapmadan başkalarının trafiğini alabilir.
- Switch, IP adresine değil MAC adresine bakarak karar verir.
- Bir paketin gönderilebilmesi için önce ARP'nin başarılı olması gerekir.
