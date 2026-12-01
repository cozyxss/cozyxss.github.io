---
no: 7
title: "Çok Adımlı Süreçler, Referer ve Location Based Access Control"
summary: "Erişim kontrolünün sürecin akışına ya da isteğin saldırganın belirlediği bir detayına (bir önceki sayfa, konum) dayandığı lab'ler. Hepsinde zincirin zayıf halkasını buluyoruz."
series: Access Control
part: 5
date: 2026-12-01 12:03:00
tags: [access control, portswigger, privilege escalation, burp]
---

Bu bölümdeki açıkların ortak noktası şu: yetki kontrolü, saldırganın etkileyebildiği bir şeye bağlanmış. Bir süreçte tek bir adıma, bir isteğin `Referer` header'ına ya da kullanıcının konumuna. Üçünde de o zayıf noktayı bulup üzerine basıyoruz.

## Lab 1 — [Multi-step process with no access control on one step](https://portswigger.net/web-security/access-control/lab-multi-step-process-with-no-access-control-on-one-step)

Bazı işlemler tek istekte değil, birden fazla adımda oluyor: değişikliği yap, onay ekranına git, onayla. Site genelde bu adımları kontrol ediyor. Ama adımlardan tek birinde bile kontrol unutulmuşsa, saldırgan doğrudan o adımın isteğini gönderip işlemi tamamlayabiliyor.

Önce admin olarak siteyi kurcaladım, kullanıcı yükseltme/düşürme işleminin nasıl olduğuna Burp'ten baktım. Son onay isteği `POST /admin-roles` ve gövdesinde `action=upgrade&confirmed=true&username=...` ile tamamlanıyordu. Bu isteği Repeater'da tuttum.

![Son onay isteği: POST /admin-roles, gövdesinde action=upgrade ve confirmed=true](/images/007/multistep-carlos.png)

Sonra admin'den çıkıp wiener olarak girdim ve bir işlem yapıp wiener'ın session cookie'sini aldım. Daha önce tuttuğum onay isteğine dönüp içindeki cookie'yi wiener'ınkiyle değiştirdim; artık istek wiener yapıyormuş gibi görünecekti. Gönderdim, çünkü asıl son onay adımında hiç yetki kontrolü yoktu, wiener kendini admin yaptı.

![Aynı onay isteği wiener'ın cookie'siyle gönderiliyor, username=wiener](/images/007/multistep-wiener.png)

## Lab 2 — [Referer-based access control](https://portswigger.net/web-security/access-control/lab-referer-based-access-control)

Bazı siteler yetkiyi `Referer` header'ına göre veriyor. Mantık şu: "bu istek `/admin` sayfasından geldiyse, demek ki yetkili." Oysa `Referer` tamamen saldırganın kontrolünde olan bir header, yani bu güvenli bir dayanak değil.

Bu lab'de admin panelindeki upgrade isteğini yakaladım ve `Referer`'ında `/admin` olduğunu gördüm. Site, bu header'da `/admin` yoksa "yetkin yok" diyordu. İsteği admin olarak Repeater'a yolladım, sonra wiener'ın cookie'sini koyup `Referer`'ı `/admin` kalacak şekilde gönderdim. Site yetki verdi ve wiener'ı upgrade ettim.

## Location-based access control

Bazı siteler erişimi kullanıcının coğrafi konumuna göre kısıtlıyor. Bankacılık uygulamaları ya da medya servisleri buna örnek; genelde yasal ya da bölgesel kısıtlar yüzünden. Bu tür kontroller çoğu zaman web proxy, VPN ya da istemci tarafındaki konum mekanizmasını manipüle ederek atlatılabiliyor. Bunun bir lab'i yoktu, sadece bilgi olarak not ediyorum.

## Lesson learned

> Çok adımlı bir süreçte güvenlik, zincirin en zayıf halkası kadardır; tek bir adımda kontrol yoksa doğrudan o adımın isteğini gönder. Ve yetkiyi, isteğin saldırganın belirleyebildiği bir parçasına (`Referer` header'ı, konum) dayandırmak güvenli değildir, çünkü o parçayı sen değil, saldırgan belirler.
