# Домик из подушек

Напиши, что есть дома, и сайт соберёт 3D-домик из подушек и одеял, проверит его на прочность и покажет шаги сборки.

- **Сайт:** https://qusderlol-glitch.github.io/domik-iz-podushek/
- **Сайт одним файлом:** [index.html](https://github.com/qusderlol-glitch/domik-iz-podushek/releases/latest/download/domik-iz-podushek.html)
- **Сканер для Android:** [domik-scanner.apk](https://github.com/qusderlol-glitch/domik-iz-podushek/releases/latest/download/domik-scanner.apk), 76 МБ

## Сканер

Пробная версия. Камера ищет вещи в комнате, меряет их и пишет список. В настоящей комнате её ещё не проверяли: что-то может не найтись, а размеры могут быть неточными.

Нужны Android 8 или новее, процессор arm64 и [поддержка ARCore](https://developers.google.com/ar/devices).

1. Скачай APK и разреши установку из браузера.
2. Разреши камеру. Если телефон попросит, поставь «Сервисы Google Play для AR».
3. Покажи камере пол, потом медленно обведи комнату.

Вещи узнаёт сам телефон, приложение никуда не отправляет кадры. Приложение использует «Сервисы Google Play для AR» (ARCore) от Google, на них действует [политика конфиденциальности Google](https://policies.google.com/privacy).

## Чужой код внутри

three.js и cannon-es (MIT), ONNX Runtime (MIT), модель D-FINE (Apache 2.0), ARCore SDK (Google). Тексты лицензий лежат в [LICENSES.txt](LICENSES.txt).
