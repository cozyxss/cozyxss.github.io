---
no: 8
title: "Erişim Kontrolünü Saldırgan Gözüyle Okumak"
summary: "OWASP'ın erişim kontrolü prensiplerini bir savunmacı yazar, bir saldırgan okur. Aynı kuralların iki tarafını yan yana koyduğum, access control serisini kapatan yazı."
series: Access Control
part: 6
date: 2026-12-01 12:02:00
tags: [access control, owasp]
---

Güvenli kod rehberlerinde sık sık "yetki kontrollerini merkezi yap", "varsayılan olarak her şeyi reddet" gibi prensipler okuruz. Ama bir sızma testi uzmanı için bu maddeler sadece bir savunma tavsiyesi değil; aynı zamanda "geliştirici bu kuralı es geçerse burayı nasıl patlatırım?" sorusunun cevabı. Bir sistemi savunmanın en iyi yolu, onu nasıl kıracağını bilmek. Access control serisini, bu iki bakışı yan yana koyarak kapatmak istedim.

## 1. Gizleme güvenlik değildir

**Savunmacı:** Bir butonu HTML'den silmek ya da id'leri şifreli göstermek güvenlik sağlamaz.

**Saldırgan:** Gizlenen her şey bir gün açığa çıkar. HTML kaynağına bakarım, yorum satırlarında unutulmuş URL'ler ararım. JavaScript dosyalarının içine gömülmüş admin API uç noktalarını bulurum. Base64 ile şifrelenmiş gibi duran ama aslında sadece kodlanmış id'leri rahatça decode ederim.

## 2. Varsayılan olarak erişimi reddet

**Savunmacı:** Yeni bir sayfa eklendiğinde önce kimseye izin verme, sonra sadece yetkililere aç.

**Saldırgan:** "Bunu kimse bulamaz" ya da "buraya yetki kontrolü koymayı unutmuşuz" denen açık kapıları ararım. Eski sürüm bir API'de yetki kontrolü varken, yeni çıkan beta sürümünde unutulmuş olabilir. Uç noktalarda sürüm düşürmeyi denerim: v3'te yetki varsa v1'de yok mu? HTTP metotlarını değiştirir, sistemin kontrolü atlayıp atlamadığına bakarım.

## 3. Tek bir merkezi mekanizma kullan

**Savunmacı:** Tüm yetki kontrolleri tek bir merkezden yönetilmeli, her sayfaya ayrı kod yazılmamalı.

**Saldırgan:** Kontroller arasındaki tutarsızlıkları ararım. Web arayüzünde kontrol yapılıyorken arka plandaki mobil API'de yok mudur? Parametreleri bir yerden başka bir yere taşırım: sistem URL'deki `?user_id=5` değerine bakıyorsa, ben isteğin gövdesine `{"user_id": 1}` eklerim. Belki sadece URL'ye bakıyordur.

## 4. Yetkiyi kod seviyesinde zorunlu kıl

**Savunmacı:** Geliştirici, her kaynağa kimin erişebileceğini açıkça kodda belirtmeli.

**Saldırgan:** Burp ile istekleri yakalar, tüm parametreleri kurcalarım. İstekte bir id varsa değiştiririm (klasik IDOR). Hiç id yoksa `username=admin` ya da `role=administrator` gibi parametreleri elle eklemeyi denerim. Sistem arkada bu parametreyi bekliyor ama bana göstermiyorsa, bu bir açıktır.

## 5. Kapsamlı test et

**Savunmacı:** Yazılan kod sadece "mutlu yol" üzerinden değil, zafiyet tarayıcıları ve manuel testlerle de denetlenmeli.

**Saldırgan:** Sadece test edilen yolları değil, kenarda kalmış unutulmuş yolları denerim. id'yi sadece bir artırmam; eksiye düşürürüm (`id=-1`), sıfır yaparım (`id=0`). URL'ye `.json`, `.xml`, `.bak` gibi uzantılar ekleyip sistemin farklı bir yorumlayıcıyla çalışıp çalışmadığına bakarım.

## Özetle

Bir saldırgan için erişim kontrolü zafiyetleri, sistemin "senin kim olduğunu biliyorum ama ne yapabileceğini kontrol etmiyorum" demesidir. Savunmacılar kuralları yazarken, saldırganlar o kuralların nerede esnetilebileceğini arar. Güvenlik gizlemekle değil, her istekte kimlik ve yetki doğrulamasıyla sağlanır.
