---
no: 4
title: "Access Control Bypass: URL ve Method Based"
summary: "Güvenlik kontrolünün uygulama kodunda değil, önündeki platform katmanında yapıldığı iki lab. İkisinde de o katmanı atlatıp arka uçtaki işlemi çalıştırıyoruz."
series: Access Control
part: 2
date: 2026-12-01 12:06:00
tags: [access control, portswigger, privilege escalation, burp]
---

Bu iki lab'de güvenlik, uygulamanın kendi kodunda değil, onun önündeki bir katmanda (platform ya da front-end) sağlanıyordu. İkisinde de yaptığım şey aynı: o katmanı atlatıp arka uçtaki asıl işlemi çalıştırmak.

## Lab 1 — [URL-based access control can be circumvented](https://portswigger.net/web-security/access-control/lab-url-based-access-control-can-be-circumvented)

Bazı sistemlerde güvenliği sadece kapıdaki görevli tutuyor. Kural şöyle bir şey: "`/admin/delete` adresine `POST` gelirse reddet." Ama işin püf noktası şu; güvenlik duvarı URL'yi engellese bile, arka uçtaki sistem isteğin içindeki bazı özel header'ları okuyup işlemi yine de yapabiliyor. Buna platform yapılandırma hatası deniyor.

O yüzden güvenlik duvarına izinli, zararsız bir yol gösteriyoruz; asıl gitmek istediğimiz yeri ise bir header'la arka uca fısıldıyoruz:

```http
GET /?username=carlos HTTP/2
Host: hedef-site.com
Cookie: session=...
X-Original-URL: /admin/delete
```

Güvenlik duvarı `GET /` gördüğü için isteği geçiriyor, arka uç ise `X-Original-URL` header'ına bakıp aslında `/admin/delete` işlemini çalıştırıyor. Bu lab'de backend bu header'a izin veriyordu, ben de istediğim URL'yi ona okutup çalıştırabildim.

## Lab 2 — [Method-based access control can be circumvented](https://portswigger.net/web-security/access-control/lab-method-based-access-control-can-be-circumvented)

Burada ise normal bir kullanıcının (wiener) kendini admin yapmasını engelleyen kontrolü atlatıyoruz.

Önce admin hesabıyla "wiener'ı admin yap" işlemini yaptım ve Burp ile isteği yakaladım. Amaç, yetki yükseltmenin hangi istekle yapıldığını görmek: `POST /admin-roles?username=wiener&action=upgrade`.

![Admin olarak yakalanan POST /admin-roles isteği, gövdesinde username=wiener ve action=upgrade](/images/004/method-post.png)

Sonra çıkıp wiener olarak girdim ve wiener'ın cookie'sini (oturum kimliğini) aldım. Admin'den yakaladığım isteği Repeater'a atıp içindeki admin cookie'sini sildim, yerine wiener'ın cookie'sini koydum. Gönderdiğimde **401 Unauthorized** yedim, çünkü kural "`/admin-roles`'a sadece adminler POST atabilir" diyordu.

İşte bypass kısmı: isteğin ilk satırındaki `POST`'u silip `GET` yaptım. Bu sefer istek geçti (200 OK) ve wiener kendini admin yaptı.

![Aynı istek GET metoduyla gönderilince başarılı oluyor](/images/004/method-get.png)

Buradaki mantık şu: HTTP metodu aslında sadece bir etiket. Geliştirici yetki kontrolünü yalnızca `POST` için koymuş, ama arka uçtaki kod metoda hiç bakmadan sadece parametrelere (`username`, `action`) göre işlem yapıyor. Metodu `GET` yapınca kontrol devreye girmiyor, kod ise işini yapmaya devam ediyor. Bu arada cookie'yi wiener'ınkiyle değiştirmemin sebebi de şu: admin'in cookie'siyle devam etseydim sistem zaten "tabii ki yapabilirsin, sen adminsin" derdi ve hiçbir şey test etmemiş olurdum. Ben normal bir kullanıcının bunu yapıp yapamayacağına bakmak istedim.

## Lesson learned

> Önce şunu sor: yetki kontrolü uygulamanın kendisinde mi, yoksa önündeki platform/front-end katmanında mı yapılıyor? Öndeki katmanda yapılıyorsa, header (`X-Original-URL`) ya da method (`POST → GET`) değiştirerek arka uca ulaşabiliyorsun.
