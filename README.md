# Proprietary files for BALMUDA Phone (A101BM / X01A)

**English** | [Русский](#русский)

Blobs from stock firmware 1.280PO.0686.a, extracted with the scripts of
[android_device_balmuda_A101BM](https://github.com/glebn2/android_device_balmuda_A101BM).
All files belong to their respective owners.

`vendor/lib/libqcodec2_v4l2codec.so` is binary-patched (error codes on resource shortage), see the
notes of [lineage_balmuda_phone](https://github.com/glebn2/lineage_balmuda_phone).

The main camera files `vendor/lib64/camera/com.qti.sensormodule.sunny_ov48b2qkc.bin` and
`com.qti.tuned.sunny_ov48b2qkc.bin` are modified: a full-FOV 4000x3000 60 fps sensor mode and video noise
reduction tuning for 30/60/120 fps video. Photo tuning is unchanged; the 32-bit `vendor/lib/camera` copies are stock.

---

## Русский

Блобы из штатной прошивки 1.280PO.0686.a, извлечённые скриптами
[android_device_balmuda_A101BM](https://github.com/glebn2/android_device_balmuda_A101BM).
Все файлы принадлежат их правообладателям.

`vendor/lib/libqcodec2_v4l2codec.so` пропатчена в двоичном виде (коды ошибок при нехватке ресурсов), см.
примечания [lineage_balmuda_phone](https://github.com/glebn2/lineage_balmuda_phone).

Файлы основной камеры `vendor/lib64/camera/com.qti.sensormodule.sunny_ov48b2qkc.bin` и
`com.qti.tuned.sunny_ov48b2qkc.bin` изменены: режим сенсора 4000x3000 60 к/с с полным углом обзора и настройка
шумоподавления видео для 30/60/120 к/с. Настройка фото не менялась; 32-битные копии в `vendor/lib/camera` штатные.
