# Nurlan Home · ESP32 Canlı Sensor Paneli

Üç ədəd **Xiaomi Mi Temperature and Humidity Monitor 2 (`LYWSD03MMC`)** sensorundan **ESP32** vasitəsilə hər 1 dəqiqədən bir toplanıb **Supabase (`sensor_readings`)** bazasına göndərilən göstəriciləri canlı izləmək üçün PWA veb-paneli.

## Arxitektura

`Xiaomi BLE sensorları (3 otaq) → ESP32 Gateway (1 dəq interval) → Supabase Postgres → GitHub Pages PWA`

## Əsas imkanlar

- **Canlı otaq kartları:** Mətbəx, Yataq otağı və Qonaq otağı üçün cari temperatur, 1 saatlıq trend, rütubət, batareya gərginliyi (`mV` + təxmini `%`), seçilmiş dövr üzrə `Min/Maks` və `CANLI / GECİKİR / KÖHNƏ` statusu.
- **Tam dövr tarixçəsi (6 saat / 24 saat / 7 gün / 30 gün):** Supabase `1000` sətir limitinə ilişmədən seçilmiş dövrü səhifələmə (`.range()`) ilə tam yükləyir, sonrakı yeniləmələrdə isə hər 30 saniyədə yalnız yeni əlavə olunan sətirləri çəkir.
- **İnteraktiv qrafiklər:** Temperatur, rütubət və batareya üzrə toxunmaqla dəqiq nöqtəni və kəsişmə xəttini (crosshair) göstərən yüksək sıxlıqlı `<canvas>` qrafikləri.
- **İqlim hədləri və xəbərdarlıqlar:** Otaqlar üzrə statistika cədvəli, fərdiləşdirilən aşağı/yuxarı temperatur və rütubət hədləri, gecikmiş sensor/zəif batareya xəbərdarlığı, səs və brauzer bildirişi.
- **İxrac və ehtiyat nüsxə:** CSV ixracı, JSON ehtiyat nüsxəsi və bərpa funksiyası.
