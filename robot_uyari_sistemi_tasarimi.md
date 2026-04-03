# Tarlis Control App - Robot Uyarı Sistemi Tasarımı

FarmDroid FD20 V2.3 kullanıcı kılavuzu (manueli) incelenmiş ve robotta oluşabilecek donanımsal/yazılımsal hatalar seviyelendirilerek aşağıda yapılandırılmış bir formatta çıkartılmıştır. Bu döküman, başka bir yapay zekaya (LLM) veya yazılımcıya kodlatılmak üzere tasarlanmıştır.

## Uyarı Seviyeleri (Severity Levels)
* **INFO**: Sürecin olağan işleyişine bağlı geçici duruşlar (örn. güneş beklenmesi).
* **WARNING**: Cihaz işlevlerini kısıtlayan ancak kalıcı hasar yaratmayan, kullanıcının müdahale etmesi veya beklemesi gereken hatalar.
* **CRITICAL**: Robotun tamamen durmasına yol açan, güvenlik ihlali yaratan, acil ve fiziksel müdahale gerektiren durumlar.

---

### 1. Emergency Stop Activated (Acil Durum Tetiklendi)
* **Level:** CRITICAL
* **Hata Açıklaması:** Robotun etrafını saran gergin acil durum güvenlik teli (safety wire) bir engele takıldı veya operatör tarafından arka paneldeki Acil Durum (Emergency Stop) butonuna basıldı.
* **Muhtemel Sebep:** Tarla sınırında beklenmeyen nesneler (araba, insan, büyük canlı), telin aşırı gevşemesi veya operatörün tehlike sezip sistemi manuel durdurması.
* **Kullanıcıya Gösterilecek Mesaj:** 🚨 Acil durum sistemi tetiklendi! Robot durduruldu. Çevreyi kontrol edin.
* **Çözüm Önerisi:** Engeli ortadan kaldırın. Sistem uzaktan sıfırlanamaz (resetlenemez). Robotun yanına giderek güvenlik telini veya acil durum butonunu fiziksel olarak düzeltin ve güvenliği onayladıktan sonra tekrar başlatın.

### 2. Out of Field (Tarla Geofence İhlali)
* **Level:** CRITICAL
* **Hata Açıklaması:** Robot, kurulum aşamasında belirlenen sanal sınırları (Geo-fence) ihlal etmiş veya ihlal etme eşiğine gelmiştir.
* **Muhtemel Sebep:** Aşırı çamur ve kaygan zemin kaynaklı yörüngeden (patikadan) sapma, veya GPS/RTK kaymaları nedeniyle robotun konumunu yanlış hesaplaması.
* **Kullanıcıya Gösterilecek Mesaj:** 🛑 Robot tanımlı tarla sınırlarının (geofence) dışına çıktı!
* **Çözüm Önerisi:** Robotu manuel sürücüyü (Joystick) kullanarak tekrar tarla içerisine güvenli alana alın. Koordinatları ve yönelimini onaylayıp otomatik modu yeniden başlatın.

### 3. Robot Stuck (Robot Sıkıştı / İlerleyemiyor)
* **Level:** CRITICAL
* **Hata Açıklaması:** Robot hareket emri almasına rağmen fiziksel olarak ilerleyemiyor.
* **Muhtemel Sebep:** Derin çamur çukurları, büyük taşlar veya motor/dişli sistemine dolanmış ot/yabancı cisimler (entangled objects).
* **Kullanıcıya Gösterilecek Mesaj:** ⚠️ Robot ilerleyemiyor! Tekerlekler veya motor sıkışmış olabilir.
* **Çözüm Önerisi:** Robotun yanına gidip operasyon modunu "Manuel"e çekin. Tekerlek, motor ve dişli takımlarındaki engelleri, otları ve çamurları temizleyin. HMI Joystick ile ileri/geri test yaptıktan sonra operasyon alanını değiştirip devam edin.

### 4. No RTK / GPS Signal (Konumlandırma Hatası)
* **Level:** WARNING
* **Hata Açıklaması:** Robot, hassas konumlandırma için gerekli olan RTK düzeltme verisini alamıyor.
* **Muhtemel Sebep:** Baz istasyonunun (Base Station) kapalı olması, bağlantı kablolarında kopukluk, veya hücresel veri (SIM) bağlantısının zayıf olması.
* **Kullanıcıya Gösterilecek Mesaj:** 📡 GPS/RTK sinyali alınamıyor! Yüksek hassasiyetli konumlandırma durdu.
* **Çözüm Önerisi:** Baz istasyonunun açık ve güce bağlı olduğundan emin olun. Tarlada internet bağlantısı varsa, HMI üzerinden "GPS sistemini yeniden başlat" adımlarını uygulayın.

### 5. Seeding Error (Ekici Sistem Hatası / Tohum Haznesi Boş)
* **Level:** WARNING
* **Hata Açıklaması:** Tohum diskinden tohum düşüşü algılanmıyor veya ekim valfi tıkalı/sıkışmış.
* **Muhtemel Sebep:** Tohum haznesinin (hoppers) boşalması, tohum algılayıcı optik sensörün (light sensor) tozlanması veya çıkış mekanizmasına yabancı cisim girmesi.
* **Kullanıcıya Gösterilecek Mesaj:** 🌱 Ekim hatası! Tohum kutusu boş olabilir veya sensör kirlenmiş.
* **Çözüm Önerisi:** Tohum haznelerini kontrol edip doldurun. Valfteki tohum sensörünü çizmeden yumuşak bir bezle veya basınçlı havayla temizleyin. HMI (Manual Function Test) üzerinden valfi aç/kapa (klik sesi) test edin.

### 6. Weeding Arm Error (Çapalama Kolu Hatası)
* **Level:** WARNING
* **Hata Açıklaması:** Ot yolma (weeding) kolları beklenen mesafede hareket edemiyor veya takılıyor.
* **Muhtemel Sebep:** Kolların önünde biriken aşırı sert toprak, taş veya mekanik sürtünme engelleri, kavrama (clutch) limitlerinin aşılması.
* **Kullanıcıya Gösterilecek Mesaj:** ⚙️ Çapalama (Weeding) kolu sıkıştı veya limiti aştı!
* **Çözüm Önerisi:** Operasyonu durdurup enerjiyi kesin (1. Solar panel, 2. Ana şalter). Çapalama kolundaki fiziksel tıkanıklığı temizleyin. "Manual Function Test" menüsünden kolun tam içeriden dışarıya esneyip esnemediğine ("Clutch Check") bakın.

### 7. Propulsion Overload (Sürüş Aşırı Yükü)
* **Level:** WARNING
* **Hata Açıklaması:** Sürüş motorlarına uygulanan çekiş yükü çok yüksek, bu yüzden robot hızı minimuma (350m/s) çekildi ancak yük azalmadı.
* **Muhtemel Sebep:** Ani dik rampalar (yanal eğimler %5 ve üzeri), yoğun nemli/ıslak zemin koşulları.
* **Kullanıcıya Gösterilecek Mesaj:** 🚜 İtme/Sürüş sisteminde aşırı zorlanma tespit edildi! Hız düşürülüyor.
* **Çözüm Önerisi:** Auto Load Controller'in devrede (ON) olup olmadığını kontrol edin. Aşırı dik veya çamurlu bölgelerde robotu zorlamayın. Zemin düzeldikçe sistem otomatik hızlanacaktır.

### 8. Battery Low / Suspended Mode (Düşük Batarya / Şarj Problemi)
* **Level:** INFO (Olağan süreç) / WARNING (Eğer paneller kapalıysa)
* **Hata Açıklaması:** Robotun lityum bataryası düşük voltaja ulaştı. Operasyon geçici olarak askıya alındı.
* **Muhtemel Sebep:** Güneşsiz (bulutlu/gece) uzun çalışma süresi. Alternatif olarak, paneller kirlenmiş veya Güneş paneli anahtarı fiziksel olarak "KAPALI (OFF)" unutulmuş olabilir.
* **Kullanıcıya Gösterilecek Mesaj:** 🔋 Akü yetersiz. Robot güneş çıkana kadar "Askıya Alındı" (Suspended) modunda bekliyor.
* **Çözüm Önerisi:** Bu durum çoğunlukla doğal bir döngüdür. Güneş paneli açıldığında şarj otomatik dolar (> 25.5V) ve robot işe koyulur. Solar Panel şalterinin açık olduğundan ve panellerin temiz olduğundan (yüksek basınçlı su KULLANMADAN) emin olun.
