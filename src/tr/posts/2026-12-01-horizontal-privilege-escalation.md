---
no: 5
title: "Horizontal Privilege Escalation"
summary: "Başka bir kullanıcının kaynağına erişmenin dört yolu: URL'deki id'yi değiştirmek, tahmin edilemeyen GUID'i bir yerden sızdırmak, yönlendirmede sızan veriyi yakalamak ve ifşa olan şifreyle admin'e kadar yükselmek."
series: Access Control
part: 3
date: 2026-12-01 12:05:00
tags: [access control, portswigger, privilege escalation, idor, burp]
---

Horizontal privilege escalation, kendi kaynaklarımın dışında başka bir kullanıcının kaynaklarına erişmek demek. İkimizin de "siparişlerim" sekmesi var ama ben gidip seninkine bakamamalıyım; işte o "bakamamalıyım" kısmının çalışmadığı durumlar bunlar. Bu bölümdeki dört lab da aynı fikrin farklı halleri.

## Lab 1 — [User ID controlled by request parameter](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter)

En temel hali. Kaynak, URL'deki bir `id` parametresiyle belirleniyor ve sunucu "bu id gerçekten sana mı ait?" diye hiç sormuyor. `id=carlos` yazdım ve carlos'un hesabı açıldı; API key'i de oradaydı.

![id=carlos ile açılan hesap sayfası, carlos'un API key'ini gösteriyor](/images/005/user-id-apikey.png)

## Lab 2 — [User ID controlled by request parameter, with unpredictable user IDs](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-unpredictable-user-ids)

Bazı uygulamalarda parametre hemen exploit edilmesin diye artan bir sayı yerine tahmin edilemez değerler kullanılıyor. GUID buna örnek, mesela `my-account?id=25c3b467-8048-447c-afd8-fb2635556c9d` gibi. Bu, başkasının id'sini tahmin etmeyi zorlaştırıyor.

Ama tahmin edilemez olması gizli olduğu anlamına gelmiyor. Bu GUID bir yerde, mesela bir mesajda ya da yorumda yanlışlıkla gösterilirse iş bitiyor. Bu lab'de carlos'un blog yazısına tıkladım, açılan sayfada userId'si (GUID olarak) duruyordu. Onu alıp kendi hesap URL'imde denedim ve carlos'un hesabına ulaştım.

![carlos'un blog yazısı sayfası; URL'de userId olarak GUID görünüyor](/images/005/guid-blog.png)

Buradan çıkardığım şey: **her yere bak.** id tahmin edilemez diye rahatlama, o değer bir yerlerde sızıyor olabilir.

## Lab 3 — [User ID controlled by request parameter with data leakage in redirect](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-data-leakage-in-redirect)

Mantıklı siteler, kafana göre id değiştirince seni login sayfasına yönlendirir; öyle tak diye carlos olamazsın. Ama bu lab'de yönlendirme olsa bile response'un içinde veri sızıyordu. İsteği gönderdim, sayfa beni login'e atıyordu ama response gövdesine baktığımda carlos'un verisi (API key'i) orada duruyordu.

![İstek login'e yönlendiriyor ama response gövdesinde carlos'un verisi sızıyor](/images/005/data-leak.png)

Yani bir sayfanın seni başka yere yönlendirmesi, asıl cevabı hiç göndermediği anlamına gelmiyor. Response'a bakmaya değer.

## Horizontal'dan vertical'a: [password disclosure](https://portswigger.net/web-security/access-control/lab-user-id-controlled-by-request-parameter-with-password-disclosure)

Bazen horizontal bir açık seni vertical'a taşıyor. Hedef kullanıcı bir admin ise, onun hesap sayfasına erişmek adminin şifresini görmek ya da değiştirmek anlamına gelebiliyor.

Bu lab'de wiener olarak girdim ve URL'deki id'yi `administrator` yaptım. Karşıma yine şifre değiştirme sayfası çıktı, ama sayfanın kaynağına baktığımda password alanının `value`'sunda adminin şifresi açıkça duruyordu. Şifreyi aldım ve admin olarak giriş yaptım. Böylece başka birinin sayfasına bakmakla başlayan iş, admin yetkisiyle bitti.

![change-password formunun kaynağında password input'unun value'sunda adminin şifresi görünüyor](/images/005/password-disclosure.png)

Kendime not: bu lab'lerde CSRF çok karşıma çıktı, merak ettim; bundan sonra ona bakacağım.

## Lesson learned

> Horizontal privilege escalation, başkasının kaynağına erişmektir. id tahmin edilemez (GUID) olsa bile her yere bak, çünkü o değer blog, mesaj ya da response gibi bir yerde sızabiliyor. Site seni yönlendirse bile response'da veri kaçabiliyor. Ve bazen başkasının sayfasına bakmak (ifşa olan bir şifre gibi) seni doğrudan admin'e taşıyor.
