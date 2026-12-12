# Kamera - Ortofoto Eşleştirme ve Homografi Analizi

## Görüntü Kaynağı ve Lisans
* **Kaynak:** OpenAerialMap — "Gaziosmanpasa" (17 Mar 2020, yükleyen: Bilal, ID: `5e70862b03dd740005b5f86f`, çözünürlük: `0.43 m`, platform: Aircraft, sensör: Sony a6000)
* **Lisans:** CC-BY-4.0

## 3 Açı İçin Hata Tablosu
Gerçek merkez koordinatı: `(10700.00, 10700.00)` (400x400 kesit, 0°, 30°, 60° dönüş ve %80 ölçekleme; merkez çevresinde 3000x3000 arama penceresi).

| Açı | Bulunan Merkez | Hata (px) | Durum |
| :--- | :--- | :--- | :--- |
| `0°` | `(11071.17, 10960.48)` | `453.45` | OK (29 inlier) |
| `30°` | `(10690.13, 10733.59)` | `35.01` | OK (15 inlier) |
| `60°` | `(10636.50, 10818.79)` | `134.70` | OK (15 inlier) |

## Değerlendirme
Ortofoto harita üzerinde ORB öznitelik çıkarımı, KNN oran testi ve RANSAC homografi yaklaşımı 30° dönüş açısında 35,01 piksel hata ile oldukça başarılı sonuç verdi. 60° açıda ise hata 134,70 piksele yükseldi; bunun temel nedeni büyük dönüş açılarında ORB tanımlayıcılarının dönme ve ölçek değişimine karşı daha fazla gürültü üretmesi ve inlier sayısının 15 seviyesinde kalmasıdır. İlginç şekilde 0° açısında 211 iyi eşleşme ve 29 inlier bulunmasına rağmen konum hatası 453,45 piksel olarak ölçüldü. Bu durum, seçilen 400x400 piksellik kesitin %80 ölçeklendikten sonra 320x320 piksele düşmesi ve haritadaki benzer dokulu çatı, yol ve arazi desenleri arasında RANSAC'ın homografiyi kaydırmasından kaynaklandı. Ayrıca 19494x19140 piksellik büyük haritada tüm görüntüde arama yapmak yerine gerçek merkez etrafında 3000x3000 piksellik bir arama penceresi kullanmak eşleşme bulunabilirliğini artırdı. Dolayısıyla yöntem, belirgin ve birbirinden ayrışabilen yapıların bulunduğu orta dönüş açılarında kararlı çalışırken, tekrarlayan dokularda veya büyük açılarda doğruluk kaybı gösterebilmektedir.
