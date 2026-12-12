# Siber Güvenlik Notlarım

Bilgisayar mühendisliği öğrencisiyim ve siber güvenlik alanında ilerlemek için
öğrendiklerimi burada not alıyorum. Notları önce defterime elle yazıyorum,
sonra burada kendi cümlelerimle özetliyorum.



---

## 1. Ağ Temelleri

### 1.1 Ağın temeli
- [x] Network nedir, nasıl çalışır
- [x] Bir bilgisayar diğeriyle nasıl haberleşir
- [x] LAN, WAN, MAN farkları ve topolojiler

### 1.2 Ağ cihazları
- [x] Hub
- [x] [Switch](01-ag-temelleri/03-switch.md)
  - [x] MAC tablosu, öğrenme, flooding, aging time
  - [x] Collision domain ve broadcast domain
  - [x] Unicast, broadcast, multicast
  - [x] Full-duplex, half-duplex, duplex mismatch
  - [x] Yönetilen ve yönetilmeyen switch
  - [x] Kablo bağlantısı: düz kablo, çapraz kablo, Auto-MDIX
  - [x] Kablolu bağlantı ile Wi-Fi farkı
- [ ] Lab 1: Switch ve MAC tablosu (Packet Tracer)
- [x] [Lab 2: Hub ve switch karşılaştırması (Packet Tracer)](01-ag-temelleri/lab-02-hub-ve-switch.md)
- [ ] Router, routing table, default gateway
- [ ] Lab 2: İki ağı router ile bağlamak (Packet Tracer)
- [ ] Modem ve access point
- [ ] Firewall: paket filtreleme, stateful, NGFW
- [ ] Sunucu ve istemci-sunucu modeli
- [ ] Ev ağımın şeması

### 1.3 Modeller ve katmanlar
- [ ] OSI modelinin 7 katmanı ve encapsulation
- [ ] Layer 1 ve Layer 2
- [ ] MAC adresi ve Ethernet çerçevesi
- [x] ARP (temel düzeyde, Lab 1'de görüldü)
- [ ] TCP/IP modeli ve OSI ile farkı
- [ ] Layer 4 ve Layer 7

### 1.4 IP adresleme
- [ ] IP adresi nedir, IPv4 ve IPv6
- [ ] Özel ve genel IP adresleri
- [ ] Subnet mask ve CIDR
- [ ] Subnetting (elle soru çözme)
- [ ] NAT
- [ ] ICMP: ping ve traceroute
- [ ] DHCP (IP dağıtan sunucu)
- [ ] DHCP Discover ve DORA süreci

### 1.5 Switch: ikinci tur 🔁
- [ ] VLAN ve trunk (802.1Q)
- [ ] VLAN'lar arası yönlendirme
- [ ] STP (Spanning Tree Protocol)
- [ ] Layer 3 switch

### 1.6 Taşıma katmanı
- [ ] Port nedir, neden bu kadar çok port var
- [ ] Bilinmesi gereken portlar (21, 22, 23, 25, 53, 80, 443, 445, 3389...)
- [ ] TCP ve UDP farkı
- [ ] TCP 3-way handshake

### 1.7 Uygulama katmanı
- [ ] DNS nedir, nasıl çalışır
- [ ] DNS kayıt türleri (A, AAAA, MX, CNAME)
- [ ] DNS adresi (DNS sunucusu) ve 53 numaralı port
- [ ] HTTP ve HTTPS
- [ ] TLS ve sertifikalar
- [ ] HTTP 80 ve HTTPS 443
- [ ] SSH, FTP, e-posta protokolleri (SMTP, POP3, IMAP)

### 1.8 Hepsini birleştir 🎯
- [ ] İnternet nasıl çalışır: "Tarayıcıya google.com yazınca neler olur?"

---

## 2. Bilgisayar ve İşletim Sistemi Temelleri
- [ ] İkilik ve onaltılık sayı sistemleri, bit ve byte
- [ ] CPU, register, bellek hiyerarşisi
- [ ] Process ve thread
- [ ] Bellek yönetimi: stack, heap, sanal bellek
- [ ] Dosya sistemi, kullanıcılar ve izinler
- [ ] Kernel ve user space
- [ ] Bir programın derlenip çalışması

## 3. Linux ve Komut Satırı
- [ ] Linux dosya sistemi yapısı
- [ ] Temel komutlar (ls, cd, grep, find, cat, chmod, chown)
- [ ] Pipe ve yönlendirme
- [ ] Process yönetimi (ps, top, kill)
- [ ] Paket yönetimi ve servisler (systemctl)
- [ ] Loglar (/var/log)
- [ ] OverTheWire – Bandit

## 4. Ağ Araçları
- [ ] Wireshark ile trafik analizi
- [ ] nmap (yalnızca kendi laboratuvarımda)
- [ ] netstat / ss, dig / nslookup, curl, traceroute

## 5. Programlama ve Betik Yazma
- [ ] Python temelleri
- [ ] Python ile basit bir port tarayıcı
- [ ] Bash betikleri
- [ ] C temelleri
- [ ] Temel HTML, JavaScript ve SQL

---

## 6. Güvenlik Temelleri
- [ ] CIA üçlüsü (gizlilik, bütünlük, erişilebilirlik)
- [ ] Kimlik doğrulama ve yetkilendirme
- [ ] Kriptografi temelleri: hash, simetrik ve asimetrik şifreleme
- [ ] OWASP Top 10

## 7. Blue Team ve Ağ Güvenliği
- [ ] Blue team için network: anormal trafik analizi
- [ ] IDS ve IPS
- [ ] Ağ segmentasyonu
- [ ] Loglar: firewall, DNS, web sunucusu
- [ ] SIEM nedir, ne işe yarar
- [ ] Port security 🔁
- [ ] Port mirroring (SPAN) 🔁
- [ ] DHCP snooping ve Dynamic ARP Inspection 🔁
- [ ] 802.1X
- [ ] Saldırıları tanımak: MAC flooding, ARP spoofing, MITM
- [ ] Kablosuz ağ güvenliği: WEP, WPA2, WPA3, evil twin

## 8. Active Directory
- [ ] Domain, kullanıcı ve grup yapısı
- [ ] LDAP (389)
- [ ] Kerberos
- [ ] Active Directory ile DNS ilişkisi
- [ ] TryHackMe – Active Directory Basics

## 9. Uzmanlık Alanları
- [ ] Siber tehdit istihbaratı (CTI): IOC, MITRE ATT&CK
- [ ] Adli bilişim (forensics): disk, bellek ve ağ incelemesi
- [ ] Assembly (x86) temelleri
- [ ] PE (Portable Executable) dosya formatı
- [ ] Tersine mühendislik

---

## Pratik Platformları
- [ ] TryHackMe – Pre Security
- [ ] TryHackMe – Cyber Security 101
- [ ] Hack The Box
- [ ] CTF yarışmaları

## Kullandığım Kaynaklar
- Professor Messer – CompTIA Network+ (YouTube)
- Practical Networking (YouTube)
- Cisco Packet Tracer ve Cisco Networking Academy
- *Computer Networking: A Top-Down Approach* – Kurose & Ross
- *Code* – Charles Petzold
- *Operating Systems: Three Easy Pieces* (OSTEP)
- nand2tetris.org



