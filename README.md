# Proprietary vendor files for BALMUDA Phone (A101BM / X01A)

**English** | [Русский](#русский)

Extracted from stock firmware `1.280PO.0686.a` (Android 12) for BALMUDA Phone, to be used with
[android_device_balmuda_A101BM](https://github.com/glebn2/android_device_balmuda_A101BM) on LineageOS 24.0.

`vendor/lib64/libqc2audio_swcodec.so` and `vendor/lib/libqc2video_codec.so` are binary-patched; see the
notes of [lineage_balmuda_phone](https://github.com/glebn2/lineage_balmuda_phone).

The 64-bit camera tuning files (`vendor/lib64/camera/com.qti.sensormodule.{sunny_ov48b2qkc,mcnex_ov8856kc}.bin`
and `com.qti.tuned.{sunny_ov48b2qkc,mcnex_ov8856kc}.bin`) are updated for `24.0-20261231` (full-FOV 60 fps
sensor modes, rear AF/HAF/PDAF and sRGB gamma tuning, front black-level/linearization and video denoise).
The 32-bit `vendor/lib/camera` copies remain stock.

Unused background services, stock QTI lights HAL, and configs overridden by the device tree
(`thermal-engine.conf`, `fstab.default`, `WCNSS_qcom_cfg.ini`, `ueventd.rc`) are excluded.

---

## Русский

Проприетарные файлы из стоковой прошивки `1.280PO.0686.a` (Android 12) для BALMUDA Phone, предназначены
для [android_device_balmuda_A101BM](https://github.com/glebn2/android_device_balmuda_A101BM) на LineageOS 24.0.

Библиотеки `vendor/lib64/libqc2audio_swcodec.so` и `vendor/lib/libqc2video_codec.so` пропатчены в двоичном
виде; подробности — в примечаниях [lineage_balmuda_phone](https://github.com/glebn2/lineage_balmuda_phone).

64-битные файлы настройки камер (`vendor/lib64/camera/com.qti.sensormodule.{sunny_ov48b2qkc,mcnex_ov8856kc}.bin`
и `com.qti.tuned.{sunny_ov48b2qkc,mcnex_ov8856kc}.bin`) обновлены для `24.0-20261231` (режимы 60 к/с с полным
углом обзора, тюнинг автофокуса и sRGB-гаммы основной камеры, калибровка уровня чёрного и шумоподавления
фронтальной камеры). 32-битные копии в `vendor/lib/camera` остаются штатными.

Неиспользуемые фоновые сервисы, штатный QTI lights HAL и конфиги, переопределяемые деревом устройства
(`thermal-engine.conf`, `fstab.default`, `WCNSS_qcom_cfg.ini`, `ueventd.rc`), исключены.
