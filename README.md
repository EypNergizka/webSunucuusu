# 🌐 Basit Java Web Sunucusu

Bu proje, **Java** kullanılarak geliştirilmiş basit bir **HTTP web sunucusudur**.  
Sunucu, çalıştırıldığında `localhost` adresinde bir web sayfası oluşturur ve bu sayfada geliştiriciye ait biyografi bilgilerini görüntüler.

---

## 📋 Proje Açıklaması

Bu uygulama `ServerSocket` sınıfını kullanarak belirli bir port (1989) üzerinden istemci bağlantılarını dinler.  
Bir web tarayıcısından `http://localhost:1989` adresine GET isteği gönderildiğinde, sunucu bir HTML sayfası üretip tarayıcıya gönderir.

HTML sayfasında:
- Ad ve soyad başlık olarak görünür.
- Öğrenci numarası yeşil renkle gösterilir.
- Biyografi kısmı **kırmızı renk**, **italik yazı tipi** ve **Comic Sans MS** fontuyla biçimlendirilmiştir.

---

## 🧠 Çalışma Mantığı

1. Sunucu başlatılır (`ServerSocket` port 1989’da dinlemeye başlar).  
2. Tarayıcıdan `http://localhost:1989` adresine erişildiğinde istek alınır.  
3. Sunucu, sabit bir HTML sayfası oluşturur.  
4. HTTP 200 OK yanıtı ile bu HTML sayfası tarayıcıya gönderilir.  
5. Bağlantı kapatılır ve yeni istemciler beklenir.

---

## 🖥️ HTML Görünümü

Sayfa açıldığında aşağıdaki örneğe benzer bir içerik gösterilir:

```html
<h1 style='color: darkblue;'>Eyüp Nergizka</h1>
<h2 style='color: darkgreen;'>Öğrenci No: 1240505025</h2>
<p style='color: red; font-size: 18px; font-family: "Comic Sans MS", cursive; font-style: italic;'>
Ben Eyüp Nergizka Kırklareli Üniversitesi Yazılım Mühendisliği 2. sınıf öğrencisiyim.
Bu yıl Java dilinde programlama öğrenmekteyim.
</p>
