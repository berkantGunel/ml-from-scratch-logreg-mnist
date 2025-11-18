# MNIST Lojistik Regresyonu (Tamamen Sıfırdan)

Bu proje lojistik regresyon algoritmasını herhangi bir makine öğrenmesi kütüphanesi kullanmadan tamamen ve sıfırdan
yalnızca Numpy ile uygulamayı amaçlar.Eğitim verisi olarak MNIST el yazısı rakamları kullanılmıştır.Çalışma özellikle lojistik regresyonun matematiksek temelini forward propagation, backward propagation, sigmoid, gradient, gradient descent vb. daha bir çok algoritmaları anlamayı hedefler.

Derin öğrenme modellerinin temel yapı taşlarından biri olan lojistik regresyonun iç mantıgını kavramak icin hazırlanmış bir eğitim projesidir. Bu yüzden bugörüldüğünden çok daha anlamlı bir projedir.

## İçerik:

- MNIST veri setinni ham IDX formatından okunması
- Sadece iki sınıfın (0 ve 1) seçilerek ikili sınıflandırma yapılması
- Görsellerin normalize edilmesi ve vektöre dönüştürülmesi.
- Ağırlık ve bias değerlerinin başlatılması
- Sigmoid fonksiyonu ile ileri besleme adımı
- Kayıp fonksiyonun(binary cross entropy) hesaplanması.

**ARA NOT:**
Binary cross entropy(bce)'nin önemi sigmoid fonksiyonu ile kullanıldıgında inanılmaz hızlı olmasıdır.
Şu şekilde düşün:
türev şu hale geliyor: y_head - y
karmasık log-türev formülleri tamamen sadeleşiyor bu sayede cok daha hızlı hesaplama mümkün.

- Türevlerin alınarak(back propogation aşaması, gradient descent içi) geri yayılım adımı.
- Gradient descent yöntemi ile parametre güncellemesi.
- Eğitim ve test doğruluklarının hesaplanması.

## AMAÇ:

Hazır ML kütüphanelerine güvenmektense lojistik regresyonun alt yapısını oluşturan tüm matematiksek adımları kullanıcıya açık hale getirmektir.
Böylece derin öğrenmenin temeli olan optimizasyon süreçleri daha anlaşılır hale gelir.

## EĞİTİM SONUCLARI:

Loj. regresyon MNIST veri setinin ikili(1 ve 0) sınıflandırma probleminde yüksek bir doğruluk elde eder.Eğitim ve test doğrulukları genellikle yüzde doksan beşin üzerindendir(bizde 100e yakın/overfit olmadan).Bu durum loj. regresyonun düşük boyutlu ve belirgin görsel ayrımlara sahip veri setlerinde oldukça güçlü bir temel model olduğunu gösterir.

## ÇIKTI:

Eğitim süresince maliyet(cost veya loss function) düzenli şekilde azaldığı gözlemlenir.
Eğitim sonucunda analizler yazdırılmıstır.
