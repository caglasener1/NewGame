# NewGame — Küllerin Altındaki Gelgit

Tarayıcıda çalışan, Türkçe, tek dosyalı bir üçüncü şahıs 3B aksiyon-macera prototipi.

## Çalıştırma

`index.html` dosyasını Chrome veya başka bir modern tarayıcıda açın. Oyun Three.js ve GLTFLoader'ı jsDelivr üzerinden, Soldier karakter modelini ve grasslight zemin dokusunu Three.js örnek sunucusundan yükler. Harici kaynaklar yüklenemezse oyun prosedürel yedek modellerle açılır.

## Kontroller

- **WASD / ok tuşları:** Hareket
- **Fare sürükleme:** Kamerayı döndürme
- **Fare tekerleği:** Yakınlaştırma / uzaklaştırma
- **Space:** Zıplama
- **F:** Saldırı
- **E:** Yakındaki nesneyle etkileşim
- **I:** Envanter paneli
- **R:** Kayıtlı oyunu sıfırlama

## Oyun akışı

- İlyas’ın balıkçı görevini başlatın.
- Tuz Kristali veya Gümüş Olta İğnesi’nden yalnızca birini alın ve İlyas’a götürün.
- Kızıl Meyve seçiminin kalıcı sonuçlarını deneyimleyin.
- Ayna Kırlangıcı ile savaşın.
- Ayna Kırlangıcı yenilince Batık Kule önünde Gelgit Muhafızı açılır ve son boss savaşı başlar.
- Envanter, görev durumu ve seçim sonuçları tarayıcının `localStorage` alanında saklanır.

## Kaynak kısıtı

Oyun yalnızca şu harici kaynakları kullanır:

- Three.js ve GLTFLoader — `cdn.jsdelivr.net`
- Soldier.glb ve grasslight-big.jpg — `threejs.org`

Diğer çevre nesneleri ve sandık modeli Three.js geometrileriyle prosedürel olarak oluşturulur.
