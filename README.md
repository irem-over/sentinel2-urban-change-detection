# Sentinel-2 ile arazi örtüsü değişimi

Gölbaşı (Ankara) çevresinde 2020–2024 arasındaki arazi örtüsü değişimini inceleyen uzaktan algılama projesi. Hedef, dört sınıfı (bitki örtüsü, yapılaşmış alan, çıplak toprak ve su) ayrı ayrı sınıflandırıp değişimleri PostGIS, GeoServer ve Leaflet ile sunmaktır.

## Veri

Copernicus Data Space Ecosystem üzerinden indirilen Sentinel-2A L2A ürünleri aynı MGRS tile'ına (T36TVK) ve göreli yörüngeye (R064) sahiptir.

| Çekim tarihi | Ürün adı | Sahne bulutluluğu |
| --- | --- | ---: |
| 19.08.2020 | `S2A_MSIL2A_20200819T083611_N0500_R064_T36TVK_20230422T223040.SAFE` | %0,937256 |
| 18.08.2024 | `S2A_MSIL2A_20240818T083601_N0511_R064_T36TVK_20240818T121650.SAFE` | %0,001201 |

Ürün kayıtları: [2020](https://stac.dataspace.copernicus.eu/v1/collections/sentinel-2-l2a/items/S2A_MSIL2A_20200819T083611_N0500_R064_T36TVK_20230422T223040), [2024](https://stac.dataspace.copernicus.eu/v1/collections/sentinel-2-l2a/items/S2A_MSIL2A_20240818T083601_N0511_R064_T36TVK_20240818T121650).

Orijinal SAFE ürünlerini [Copernicus Browser](https://browser.dataspace.copernicus.eu/) üzerinden indirip `data/` klasörüne çıkartın. Ham veriler Git tarafından takip edilmez.

- 10 m: B02, B03, B04, B08
- 20 m: B11, B12, SCL

Her iki ürün için gerekli yedi JP2 dosyasının bulunduğu yerel ortamda kontrol edilmiştir.

## Çalışma alanı (AOI)

Mogan ve Eymir gölleri ile Gölbaşı çevresini kapsayan 20 × 20 km (400 km²) dikdörtgen. QGIS'te açılabilen `config/aoi.gpkg` dosyasının katman adı `aoi` olup koordinat sistemi EPSG:32636 (UTM 36N)'dir.

| Sınır | Değer (m) |
| --- | ---: |
| X min | 473000 |
| Y min | 4396000 |
| X max | 493000 |
| Y max | 4416000 |

Her iki ürün AOI'yi geometrik olarak tamamen kapsar. 20 m SCL rasterları AOI'ye kırpılarak 1000 × 1000 pikselde SCL 4 (bitki), 5 (bitkisiz yüzey) ve 6 (su) geçerli kabul edilmiştir.

| Kontrol | Geçerli piksel oranı |
| --- | ---: |
| 2020 | %99,7348 |
| 2024 | %99,6449 |
| Ortak | %99,5707 |

Ortak maske 995707 pikseli (398,2828 km²) kapsar. Bu oran sınıflandırma doğruluğu değildir; yalnızca seçilen geçerlilik maskesini ifade eder.

## Yerel altyapı

Docker Desktop çalışırken:

```bash
docker compose up -d
docker compose ps
docker compose exec postgis pg_isready
```

GeoServer: http://localhost:8080/geoserver/web

PostGIS: `localhost:5432`, veritabanı `gis_db`.

Kartoza GeoServer 2.25.0 imajında CORS filtresi `DISABLE_CORS: "false"` ile açık bırakılır. Servis başladıktan sonra HTTP yanıtında CORS başlığını kontrol etmek için:

```bash
curl -s -D - -o /dev/null -H 'Origin: http://localhost:8000' \
  'http://localhost:8080/geoserver/wms?service=WMS&request=GetCapabilities'
```

Yanıtta `Access-Control-Allow-Origin: *` beklenir. Bu ayarlar ve compose dosyasındaki örnek parolalar yalnızca yerel geliştirme içindir; servisleri internet üzerinde yayınlamayın.

## Veri atfı

Contains modified Copernicus Sentinel data [2020, 2024].
