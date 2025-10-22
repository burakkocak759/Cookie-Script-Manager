# Chrome Web Store Gizlilik Uygulamaları - İzin Gerekçeleri

## 🔐 İzin Gerekçeleri (Privacy Practices)

### 📋 **Tek Amaç Açıklaması (Single Purpose)**
```
Bu eklenti, web geliştiricileri için gelişmiş cookie yönetimi ve JavaScript betik oluşturma aracıdır. Ana amacı, kullanıcıların web sitelerindeki cookie'leri yönetmesine, özel betikler oluşturmasına ve API entegrasyonları yapmasına olanak sağlamaktır. Eklenti sadece bu temel işlevleri yerine getirir ve başka amaçlarla kullanılmaz.
```

### 🍪 **cookies İzni**
```
Cookie'leri okuma, düzenleme, silme ve yönetme işlemleri için gereklidir. Kullanıcılar mevcut web sitelerindeki cookie'leri görüntüleyebilir, düzenleyebilir, JSON formatında dışa aktarabilir ve yeni cookie'ler ekleyebilir. Bu izin eklentinin temel işlevi olan cookie yönetimi için zorunludur.
```

### 📑 **tabs İzni**
```
Aktif sekme bilgilerini almak ve betik düzenleme sayfasını açmak için gereklidir. Kullanıcı hangi web sitesinde olduğunu tespit etmek, site-spesifik betikler oluşturmak ve options sayfasını yönetmek için kullanılır. Sekme içeriğine erişim sağlamaz, sadece URL ve temel bilgileri alır.
```

### 🎯 **activeTab İzni**
```
Mevcut aktif sekmedeki cookie'leri okumak ve site-spesifik betikleri çalıştırmak için gereklidir. Kullanıcı eklenti popup'ını açtığında, o anki web sitesinin cookie'lerini görüntüleyebilmesi ve betiklerini çalıştırabilmesi için bu izin zorunludur. Sadece kullanıcının aktif olarak bulunduğu sekmeye erişim sağlar.
```

### 💾 **storage İzni**
```
Kullanıcının oluşturduğu betikleri, eklenti ayarlarını ve API konfigürasyonlarını kaydetmek için gereklidir. Tüm veriler kullanıcının cihazında yerel olarak saklanır. Kullanıcı betiklerinin, cookie ayarlarının ve tercihlerinin kalıcı olarak saklanması için bu izin zorunludur.
```

### 📝 **scripting İzni**
```
Kullanıcının oluşturduğu JavaScript betiklerini web sayfalarında çalıştırmak için gereklidir. Tampermonkey benzeri işlevsellik sağlayarak, kullanıcıların kendi yazdığı betikleri otomatik olarak çalıştırmasına olanak tanır. Sadece kullanıcının açıkça oluşturduğu ve etkinleştirdiği betikler çalıştırılır.
```

### 📋 **clipboardWrite İzni**
```
Cookie verilerini ve betik kodlarını JSON formatında panoya kopyalamak için gereklidir. Kullanıcılar cookie'lerini başka uygulamalarda kullanmak üzere kolayca kopyalayabilir ve betik kodlarını paylaşabilir. Sadece kullanıcının açık isteği üzerine veri panoya kopyalanır.
```

### ⏰ **alarms İzni**
```
Betiklerin belirli aralıklarla otomatik çalışması ve zamanlı görevler için gereklidir. Kullanıcılar betiklerini periyodik olarak çalıştırmak isteyebilir (örn: her 5 dakikada bir cookie kontrolü). Bu izin zamanlı otomasyonlar için kullanılır.
```

### 🌐 **Ana Makine İzni (Host Permissions)**
```
Tüm web sitelerinde cookie yönetimi ve betik çalıştırma için gereklidir. Eklenti herhangi bir web sitesinde çalışabilmelidir çünkü kullanıcılar farklı sitelerde cookie yönetimi yapmak isterler. Ayrıca API entegrasyonları için localhost ve belirli IP adreslerine erişim gereklidir. Sadece kullanıcının açıkça istediği işlemler gerçekleştirilir.
```

### 🔗 **Uzak Kod Kullanımı (Remote Code)**
```
Bu eklenti uzak kod kullanmaz. Tüm JavaScript kodu eklenti paketinin içinde yer alır ve yerel olarak çalıştırılır. Kullanıcıların oluşturduğu betikler de yerel olarak saklanır ve çalıştırılır. Herhangi bir uzak sunucudan kod indirilmez veya çalıştırılmaz. API çağrıları sadece veri alışverişi için kullanılır, kod çalıştırma için değil.
```

## 📊 **Veri Kullanımı Onayı**

### ✅ **Geliştirici Program Politikaları Uyumluluğu**
```
Bu eklentinin veri kullanımı Google Chrome Web Store Geliştirici Program Politikaları'na tamamen uygundur:

1. Sadece açıklanan amaçlar için veri kullanılır
2. Kullanıcı onayı olmadan veri toplanmaz
3. Kişisel veriler üçüncü taraflarla paylaşılmaz
4. Tüm veriler yerel olarak saklanır
5. Şeffaf veri kullanımı politikası mevcuttur
6. Kullanıcı istediği zaman verilerini silebilir
7. Minimum gerekli izinler kullanılır
8. Güvenlik önlemleri alınmıştır

Eklenti sadece cookie yönetimi ve betik oluşturma amacıyla tasarlanmış olup, bu amaçların dışında herhangi bir veri toplama veya kullanım gerçekleştirmez.
```

## 📝 **Store'da Girilecek Kısa Açıklamalar**

### cookies
```
Web sitelerindeki cookie'leri görüntülemek, düzenlemek ve yönetmek için
```

### tabs
```
Aktif sekme bilgilerini almak ve betik düzenleme sayfasını açmak için
```

### activeTab
```
Mevcut web sitesinin cookie'lerini okumak ve betikleri çalıştırmak için
```

### storage
```
Kullanıcı betiklerini, ayarları ve konfigürasyonları kaydetmek için
```

### scripting
```
Kullanıcının oluşturduğu JavaScript betiklerini çalıştırmak için
```

### clipboardWrite
```
Cookie verilerini ve betik kodlarını panoya kopyalamak için
```

### alarms
```
Betiklerin zamanlı otomatik çalışması için
```

### Host Permissions
```
Tüm web sitelerinde cookie yönetimi ve API entegrasyonu için
```

## 🎯 **Kullanım Talimatları**

1. **Chrome Web Store Developer Dashboard'a** gidin
2. **Eklentinizi** seçin
3. **"Gizlilik uygulamaları"** sekmesine gidin
4. **Her izin için** yukarıdaki kısa açıklamaları girin
5. **"Tek amaç açıklaması"** alanına tek amaç açıklamasını girin
6. **"Uzak kod kullanımı"** için "Hayır" seçin ve açıklamayı girin
7. **Veri kullanımı onayını** işaretleyin
8. **"Taslağı Kaydet"** butonuna tıklayın

## ✅ **Kontrol Listesi**

- [ ] Tek amaç açıklaması girildi
- [ ] cookies izni açıklandı
- [ ] tabs izni açıklandı  
- [ ] activeTab izni açıklandı
- [ ] storage izni açıklandı
- [ ] scripting izni açıklandı
- [ ] clipboardWrite izni açıklandı
- [ ] alarms izni açıklandı
- [ ] Host permissions açıklandı
- [ ] Uzak kod kullanımı "Hayır" seçildi
- [ ] Veri kullanımı onaylandı
- [ ] En az 1 ekran görüntüsü yüklendi
- [ ] İletişim e-postası doğrulandı
- [ ] Taslak kaydedildi
