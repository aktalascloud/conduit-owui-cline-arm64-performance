# Conduit · Open WebUI · Android ARM64

[Скачать · Download](https://github.com/aktalascloud/conduit-owui-cline-arm64-performance/releases/latest) · [English](#english) · [Патчи · Patches](patches/README.md) · [Upstream](https://github.com/cogwheel0/conduit) · [License](LICENSE)

## Русский

Установите подписанный APK для ARM64 и подключитесь к своему серверу WebUI. Сохранены ID приложения `io.github.aktalascloud.conduit` и подпись для обновлений.

- Голосовые VRM, ограничение памяти текстур, повторное использование аудиобуферов.
- Синхронизация и очередь чатов, формулы Markdown, обработка возврата из фона во время стриминга.
- Flutter AOT и R8. Нативные SQLite, dartjni и ONNX Runtime/JNI собраны с O3 и ThinLTO для ARMv8-A. Проверка на телефоне отложена.

## English

Install the signed ARM64 APK and connect to your WebUI server. The app ID and signing identity support upgrades.

The fork adds bounded VRM textures, reusable voice buffers, chat queue and sync fixes, Markdown math handling and safer foreground streaming. Flutter uses release AOT and R8. SQLite, dartjni and ONNX Runtime/JNI target ARMv8-A with O3 and ThinLTO. Device testing is deferred.

## Сборка · Build

Python 3.12+, Git, GitHub CLI · `Build.cmd status` → `Build.cmd build`

Патчи уже применены. Для воспроизведения начните с [официальной базы](https://github.com/cogwheel0/conduit/tree/c1372fc9eead16c5cf2f2f2d5f508fae81f2552e) и следуйте [порядку](patches/series). [Манифест](patches/manifest.json) содержит пути и SHA-256.

Patches are already applied. Replay [series](patches/series) only on the pinned upstream commit. The manifest lists files and checksums.

[Проверенный релиз · Verified release](https://github.com/aktalascloud/conduit-owui-cline-arm64-performance/releases/tag/daily-20261226-0c8d9975) · [Source 0c8d99759](https://github.com/aktalascloud/conduit-owui-cline-arm64-performance/tree/0c8d99759f3041ba2b46d623b362a45e28eaff66) · [CI](https://github.com/aktalascloud/conduit-owui-cline-arm64-performance/actions/runs/51905821540)

SHA-256 · `cf3ce7f16aca0e3ee0d62feacff037173eb57e1f72922256fffe100b8b98481b`
