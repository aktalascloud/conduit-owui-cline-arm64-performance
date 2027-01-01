# Applied downstream patches: conduit

Only currently applied maintainer differences from the exact official baseline are included.
Содержит только текущие применённые нами отличия от указанного официального upstream.
Mainstream-only commits, rejected proposals and reverted experiments are excluded.
Коммиты самого mainstream, неприменённые предложения и отменённые эксперименты исключены.

Official baseline: `c1372fc9eead16c5cf2f2f2d5f508fae81f2552e`. Downstream snapshot: `ac99ca28e19a1f04504dab4098cd2a556936c3a0`.
Patches are already applied in this fork. Apply `series` only to a clean checkout of that exact baseline.
В этом форке патчи уже применены. `series` предназначен только для чистого checkout указанной базы.
Apply the numbered patches in the order listed in `series`. Each row describes one topic.
Накладывайте патчи в порядке файла `series`. Изменения в общих файлах остаются вместе.
The manifest records each patch’s exact file list and SHA256.

Open WebUI client with account-isolated VRM/cache/call controls, provider and persistence adaptations, permanent signed ARM64 packaging.

| Order | Patch | Description | Files |
|---:|---|---|---:|
| 1 | [01-vad-buffers.patch](01-vad-buffers.patch) | Reuse PCM and ONNX inference buffers for voice activity detection / Переиспользует буферы PCM и ONNX для детектора речи. | 12 |
| 2 | [02-long-chat-rendering.patch](02-long-chat-rendering.patch) | Reuse measured row heights and prepared Markdown on remount / Повторно использует высоты строк и подготовленный Markdown при прокрутке длинного чата. | 4 |
| 3 | [03-backend-navigation.patch](03-backend-navigation.patch) | Preserve normal account routing after retiring the standalone backend / Сохраняет штатный выбор аккаунта после удаления отдельного backend. | 1 |
| 4 | [04-voice-vrm.patch](04-voice-vrm.patch) | Bind avatars to account and file identity, bound textures and cache, and adapt voice controls / Привязывает VRM к аккаунту и файлу, ограничивает текстуры и кэш и адаптирует голосовые кнопки. | 22 |
| 5 | [05-provider-compatibility.patch](05-provider-compatibility.patch) | Adapt direct-provider profiles, MiniMax transport and default-model handling / Адаптирует профили прямых провайдеров, транспорт MiniMax и выбор модели по умолчанию. | 10 |
| 6 | [06-chat-persistence.patch](06-chat-persistence.patch) | Adapt chat payloads, outbox and sync to Open WebUI persistence / Адаптирует сообщения, очередь отправки и синхронизацию к хранению Open WebUI. | 11 |
| 7 | [07-localization.patch](07-localization.patch) | Translate fork UI labels / Переводит подписи интерфейса форка. | 16 |
| 8 | [08-arm64-native.patch](08-arm64-native.patch) | Qualify ARM64 native libraries, toolchains, cache and binary verification / Проверяет ARM64-библиотеки, инструменты, кэш и свойства бинарников. | 11 |
| 9 | [09-markdown.patch](09-markdown.patch) | Handle inline fences and TeX spans with their regression tests / Обрабатывает встроенные блоки Markdown и формулы TeX, включает проверки. | 3 |
| 10 | [10-terminal-providers.patch](10-terminal-providers.patch) | Remove the Cline entry and check the dependency boundary / Убирает пункт Cline и проверяет отсутствие его зависимостей. | 2 |
| 11 | [11-android-streaming.patch](11-android-streaming.patch) | Defer service stop until the latest Android foreground start arrives (#2142) / Устраняет сбой при быстром возврате в приложение, откладывая остановку фонового сервиса до завершения запуска. | 3 |
| 12 | [12-android-package.patch](12-android-package.patch) | Configure signed ARM64 Android package, manifests and Dart dependency locks / Настраивает подпись и сборку ARM64 APK, манифесты и фиксированные Dart-зависимости. | 5 |
| 13 | [13-portable-install.patch](13-portable-install.patch) | Provide portable build commands and the fork installer / Добавляет команды переносимой сборки и установщик. | 4 |
| 14 | [14-ci-build.patch](14-ci-build.patch) | Pin toolchains and package inputs, and run the fork build and publication checks / Закрепляет инструменты и входы сборки, запускает проверки пакетов и публикации. | 11 |
| 15 | [15-project-docs.patch](15-project-docs.patch) | Setup, license and packaged index of applied patches / Инструкции, лицензия и указатель на патчи в пакете. | 2 |
| 16 | [16-measurement-records.patch](16-measurement-records.patch) | Archived measurements only, excluded from runtime / Архив замеров. Не меняет работу приложения. | 1 |
