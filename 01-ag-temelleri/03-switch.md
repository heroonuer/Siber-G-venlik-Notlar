# Switch

## Switch nedir?
Switch, aynı ağdaki bilgisayar, sunucu, yazıcı gibi cihazları birbirine bağlar.
Gelen veriyi tüm cihazlara değil, sadece ilgili cihazın bağlı olduğu porta
gönderir. OSI modelinin 2. katmanında (veri bağlantı katmanı) çalışır ve MAC
adreslerine bakar, IP adresleriyle ilgilenmez. Bu katmanda veri birimine
çerçeve (frame) denir.

## Hub ile farkı
Hub, OSI modelinin 1. katmanında (fiziksel katman) çalışır. MAC adresine bakmaz,
gelen veriyi tüm portlara gönderir. Switch'ten farkı budur: Switch MAC adresine
bakıp veriyi sadece ilgili porta gönderir.

**Güvenlik:** Hub verileri ilgili olmayan portlara da gönderdiği için ağdaki bir
saldırgan hiçbir şey yapmadan başkalarının trafiğini alabilir. Switch'te ise
bunun için MAC flooding veya ARP spoofing gibi bir saldırı yapması gerekir.

**Performans:** Hub'a bağlı bütün cihazlar aynı hattı paylaşır. Aynı anda veri
gönderen cihazların sinyalleri çarpışır ve tekrar gönderilmesi gerekir. Cihaz
sayısı arttıkça çarpışmalar artar ve ağ yavaşlar.

![Hub paketi Saldırgan'a da gönderiyor](lab02-hub-saldirgan.png.png)

> 🔬 Bu farkı Packet Tracer'da görmek için: [Lab 2: Hub ve switch karşılaştırması](lab-02-hub-ve-switch.md)

## MAC tablosu nasıl dolar?
Switch, hangi cihazın hangi portta olduğunu MAC tablosunda tutar.

1. **Öğrenme:** Bir çerçeve switch'e geldiğinde, switch çerçevenin **kaynak MAC
   adresine** bakar ve bu adresi çerçevenin geldiği portla birlikte tabloya yazar.
2. **İletme:** Switch çerçevenin **hedef MAC adresine** bakar, MAC tablosunda
   bu adresin hangi portta olduğunu bulur ve çerçeveyi sadece o porta gönderir.
3. **Flooding:** Hedef MAC adresi tabloda yoksa, switch çerçeveyi geldiği port
   hariç bütün portlara gönderir. Hedef cihaz cevap verdiğinde switch onun
   portunu da öğrenir ve flooding durur.
4. **Aging time:** Bir cihazdan belirli bir süre çerçeve gelmezse kaydı silinir.
   Cisco'da bu süre varsayılan olarak 300 saniyedir. Kablo çekildiğinde de o
   porttan öğrenilen kayıtlar silinir.

**Kısaca:** Switch kaynaktan öğrenir, hedefe göre iletir, bilmiyorsa herkese
gönderir.

**Önemli:** Bir cihaz tabloya ancak bir çerçeve **gönderdiğinde** girer. Lab 1'de
PC1, ARP sorgusunu aldığı hâlde hiçbir şey göndermediği için tabloda yoktu.

Switch IP adresine bakmaz ve ARP yapmaz. IP adresinden MAC adresini bulmak
(ARP), bilgisayarların işidir.

## Collision domain ve broadcast domain

**Collision (çarpışma):** Bir kablo üzerinde aynı anda yalnızca bir sinyal
düzgün iletilir. İki cihaz aynı anda ortama veri gönderirse sinyaller karışır,
bozulur ve iki cihazın da veriyi tekrar göndermesi gerekir. Bu yüzden
çarpışmalar ağı yavaşlatır.

**Collision domain:** Birbirinin sinyaliyle çarpışabilecek cihazların grubu.
- Hub'da bütün portlar tek bir collision domain'dir. 4 bilgisayar = 1 collision domain.
- Switch'te her port ayrı bir collision domain'dir. 4 bilgisayar = 4 collision domain.

**Broadcast:** Bir cihazın ağdaki herkese gönderdiği mesaj. Hedef MAC adresi
FFFF.FFFF.FFFF'dir ve gönderen hariç herkese gider. Cihaz kime soracağını
bilmediğinde kullanılır. Örnek: ARP sorgusu ("192.168.1.12 kimin?"),
DHCP Discover.

**Broadcast domain:** Bir broadcast mesajının ulaşabildiği cihazların grubu.
- Switch broadcast'i bütün portlarına iletir. 4 bilgisayar = 1 broadcast domain.
- Broadcast domain'i bölen cihaz router'dır. Router'ın her arayüzü ayrı bir
  broadcast domain'dir.

| Cihaz | Collision domain'i böler mi? | Broadcast domain'i böler mi? |
|---|---|---|
| Hub | Hayır | Hayır |
| Switch | Evet | Hayır |
| Router | Evet | Evet |

**Akılda kalması için:** Hub (L1) hiçbir şeyi bölmez, switch (L2) sadece
collision domain'i böler, router (L3) ikisini de böler.

## Unicast, broadcast, multicast

| Tür | Kime gider? | Hedef MAC | Örnek |
|---|---|---|---|
| Unicast | Belirli bir cihaza | O cihazın MAC adresi | Ping, web sitesi açmak |
| Broadcast | Gönderen hariç herkese | FFFF.FFFF.FFFF | ARP sorgusu, DHCP Discover |
| Multicast | Belirli bir gruba | Özel multicast adresi | IPTV, video konferans |

**Multicast neden var?** Aynı veriyi 100 kişiye göndermek için 100 ayrı unicast
yerine tek bir multicast yeterlidir. Böylece ağ aynı veriyi bir kez taşır.
Günlük hayattaki karşılığı bir WhatsApp grubu: Mesaj bir kez atılır, sadece
gruptakiler alır.

**Bir paketin türünü, nasıl iletildiği değil hedef MAC adresi belirler.**
Lab 2'de hub ping paketini herkese gönderdi ama paketin hedefi KURBAN 2'nin
MAC adresiydi, yani paket unicast'ti.

### Flooding neden broadcast değildir?
- Flooding'de çerçevenin hedef MAC adresi belirli bir cihazın adresidir, yani
  çerçeve unicast'tir. Switch sadece hedefin yerini bilmediği için onu bütün
  portlara kopyalar. Diğer cihazlar çerçeveyi alır ve atar.
- Flooding, switch hedefi öğrendiğinde durur. Broadcast ise MAC tablosu dolu
  olsa bile her zaman herkese gider.

## Full-duplex ve half-duplex

| | Half-duplex | Full-duplex |
|---|---|---|
| Veri yönü | İki yöne gider ama aynı anda değil, sırayla | Aynı anda iki yöne gider |
| Benzetme | Telsiz | Telefon görüşmesi |
| Çarpışma | Olur | Olmaz |
| Nerede | Hub, Wi-Fi | Switch'e bağlı kablolu bağlantılar |

**Full-duplex'te neden çarpışma olmaz?** Ethernet kablosunda gönderme ve alma
için ayrı tel çiftleri vardır. Bu kanallar birbirinden ayrı olduğu için iki
yön birbirini engellemez. Switch portunda da yalnızca iki uç (bilgisayar ve
switch) bulunur.

**Wi-Fi neden half-duplex?** Havada ayrı kanallar yoktur. Aynı kanaldaki bütün
cihazlar aynı frekansı paylaşır ve sırayla konuşmak zorundadır.

**Duplex mismatch:** Bağlantının bir ucu full, diğer ucu half-duplex'e
ayarlanırsa bağlantı çalışır ama çok yavaş ve hatalı olur. Çözüm, iki ucu da
otomatiğe (auto-negotiation) almaktır.

## Yönetilen ve yönetilmeyen switch

| | Yönetilmeyen (unmanaged) | Yönetilen (managed) |
|---|---|---|
| Kurulum | Tak-çalıştır | Yapılandırma gerekir |
| Ayar | Yok, ayarları değiştirilemez | IP adresi var, ayarları değiştirilebilir |
| Yönetim | Yok | Komut satırı (CLI, SSH), web arayüzü, SNMP |
| Özellikler | Sadece temel switch işi | VLAN, STP, port security, port mirroring |
| Nerede | Ev, küçük ofis | Şirket, okul, veri merkezi |

Packet Tracer'daki 2960 yönetilen bir switch'tir. Lab 1'de CLI'a bağlanıp
`show mac address-table` komutuyla MAC tablosunu görebildim.

**Güvenlik açısından:** Yönetilmeyen switch'te hiçbir denetim yoktur. Boş bir
porta bağlanan biri hemen ağın parçası olur. Yönetilen switch'te port security
ve 802.1X gibi önlemler alınabilir, ama switch'in kendisi de korunmalıdır.
Varsayılan şifreyle bırakılmış ya da şifresiz Telnet ile yönetilen bir switch
ağın en zayıf halkası olur. Bu yüzden yönetim için Telnet yerine SSH kullanılır.

## Kablo bağlantısı

| Bağlantı | Kablo | Neden |
|---|---|---|
| Bilgisayar ↔ Switch | Düz kablo (straight-through) | Farklı türden cihazlar |
| Router ↔ Switch | Düz kablo | Farklı türden cihazlar |
| Bilgisayar ↔ Bilgisayar | Çapraz kablo (crossover) | Aynı türden cihazlar |
| Switch ↔ Switch | Çapraz kablo | Aynı türden cihazlar |

**Neden?** Bilgisayar 1-2 numaralı pinlerden gönderir, 3-6 numaralı pinlerden
alır. Switch ise tam tersini yapar. Düz kabloda pinler birebir eşleştiği için
bilgisayarın gönderme telleri switch'in alma tellerine denk gelir. İki
bilgisayar ise aynı pinlerden gönderdiği için, telleri çaprazlayan bir kablo
gerekir.

**Auto-MDIX:** Modern cihazların çoğu karşı tarafı algılayıp gönderme ve alma
pinlerini kendisi değiştirir. Bu yüzden pratikte kablo türü çoğu zaman fark
etmez. Ama Packet Tracer'da yanlış kablo seçilirse bağlantı kırmızı yanabilir.

## Güvenlik açısından

**MAC flooding:** Saldırgan switch'in MAC tablosunu binlerce sahte MAC adresiyle
doldurur. Tablo dolunca switch yeni cihazların yerini öğrenemez ve hub gibi
davranmaya başlar: Her çerçeveyi bütün portlara gönderir. Böylece saldırgan,
başkalarının trafiğini dinleyebilir.
- **Savunma:** Port security (bir porta sadece belirli MAC adreslerinin
  bağlanmasına izin vermek)

**ARP spoofing:** Bilgisayarlar ARP cevaplarının doğru olup olmadığını kontrol
etmez. Saldırgan "192.168.1.1 benim" gibi sahte ARP cevapları gönderir ve
kurbanın trafiğini kendi üzerinden geçirir. Ortadaki adam (MITM) saldırılarının
klasik yolu budur.
- **Savunma:** Dynamic ARP Inspection (ikinci turda)

**Boş prizler:** Kurumsal ağdaki boş bir prize bağlanan biri, switch
yönetilmiyorsa ya da yapılandırılmamışsa hemen ağın parçası olur.
- **Savunma:** Kullanılmayan portları kapatmak, port security, 802.1X

## İlgili lablar
- Lab 1: Switch ve MAC tablosu (yakında)
- [Lab 2: Hub ve switch karşılaştırması](lab-02-hub-ve-switch.md)

## İkinci turda çalışılacaklar
- VLAN ve trunk
- STP
- Port security
- Port mirroring (SPAN)
