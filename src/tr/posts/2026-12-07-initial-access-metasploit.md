---
no: 10
title: "Initial Access: searchsploit, Metasploit ve Reverse Shell"
summary: "Enumeration'da bulduğun versiyonu açığa çevirmek: searchsploit ve Metasploit ile exploit arama, exploit ile payload farkı ve bir türlü oturmayan reverse shell mantığı."
section: pentest
series: Pentest Temelleri
part: 1
tags: [pentest, tryhackme, metasploit, initial access]
---

Enumeration'da açık servisleri, portları ve versiyonları bulduk. Sırada bunları gerçek bir erişime çevirmek var.

## Açık arama: searchsploit ve Metasploit

Bulduğun servisin versiyonunu alıp `searchsploit [servis adı]` diye aratıyorsun. Bu, o versiyonda bilinen bir açık ya da zayıflık var mı diye bakıyor.

Aynı işi doğrudan Metasploit ile de yapabilirsin. İçinde hem açıklar listeleniyor hem de hazır exploit'ler var. `msfconsole` ile açılıyor, sonra `search [servis / versiyon]` ile bulduklarında bir açık var mı diye arıyorsun.

## Exploit ile payload farkı

Bu ikisini ilk başta karıştırmıştım, aslında ayrı şeyler:

- **Exploit:** bir zafiyeti kullanıp kapıyı açan yöntem. "Şu versiyonda şu hata var, bunu şöyle tetiklersem içeri girerim" kısmı, yani tekniğin kendisi.
- **Payload:** kapı açıldıktan sonra içeride çalışacak olan kod. Asıl yaptırmak istediğin şey, mesela sana bir shell açması.

Metasploit'in klasik benzetmesiyle: **exploit = silah, payload = mermi.** Silah mermiyi hedefe ulaştıran mekanizma, mermi de asıl işi yapan şey. Aynı exploit'e farklı payload takabilirsin, aynı silaha farklı mermi gibi.

## Reverse shell nedir?

Önce **shell**: bir makinede komut satırı erişimi. Hedefte shell'in varsa, orada komut çalıştırabiliyorsun demek.

İki yol var:

- **Bind shell:** hedef bir port açıp bekler, sen ona bağlanırsın. Sorun şu ki firewall'lar dışarıdan hedefe gelen bağlantıları genelde engeller.
- **Reverse shell:** tam tersi. Hedef sana bağlanır. Sen kendi makinende dinlemede beklersin, exploit hedefe "git şu IP'ye bağlan" dedirtir, hedef sana geri döner ve o bağlantı üzerinden shell'i alırsın.

Neden ters? Çünkü firewall'lar dışarı çıkan bağlantılara genelde izin verir, içeri girene vermez. O yüzden sen hedefin kapısını çalmak yerine (engelli), hedefe kendini aratırsın (serbest). Telefon gibi düşün: sen hedefi arıyorsun ama açmıyor; reverse shell'de ise hedefi sana aratıyorsun, hat açılınca emirleri sen veriyorsun.

Akış şöyle:

```
1. Senin makinen:   nc -lvnp 4444          (dinlemeye geç)
2. Exploit + payload: hedefe "SENIN_IP:4444'e bağlan ve shell ver" dedirt
3. Hedef sana bağlanır ───►  artık yazdığın komutlar hedefte çalışır
```

Yani payload çoğu zaman tam da bu olur: "geri bağlan ve shell aç." Exploit kapıyı açar, payload reverse shell'i başlatır, sen de dinlediğin yerden hedefe komut girersin.

## Lesson learned

> Enumeration'da bulduğun versiyonu `searchsploit` ya da Metasploit'te arat. Exploit kapıyı açar, payload içeride çalışır, çoğu zaman da bu payload bir reverse shell olur: hedefi kendine bağlatırsın, çünkü firewall dışarı çıkışa izin verir, içeri girişe vermez.
