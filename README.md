# LiWo · Light of the World

<!-- liwo-launcher -->

### LiWo Portable

**[Скачать LiWo Portable 1.4.14 с исходниками и Python](https://github.com/Leshy152/States-Server-minecraft-Public/releases/download/states-launcher-channel/LiWo-Portable-1.4.14.zip)**

Распакуйте весь ZIP и откройте `LiWo.cmd`. Сборку Minecraft обновляйте кнопкой **Обновить**. Когда появится уведомление о новой версии самого лаунчера, скачайте её ZIP вручную.

SHA-256 архива Portable

`af40664c4ecf5396acc1a6e03b58f16830570b519ac63cbcfd4322907b59cda2`

[Подписанный манифест Portable](https://github.com/Leshy152/States-Server-minecraft-Public/releases/download/states-launcher-channel/LiWo-Portable-1.4.14.json) · [Проверить хеш архива в VirusTotal](https://www.virustotal.com/gui/file/af40664c4ecf5396acc1a6e03b58f16830570b519ac63cbcfd4322907b59cda2)

### Установить сборку без лаунчера LiWo

[Скачать сборку Minecraft (.zip)](https://github.com/Leshy152/States-Server-minecraft-Public/releases/latest/download/states-client.zip) · [Адрес сервера и SHA-256 сборки](https://github.com/Leshy152/States-Server-minecraft-Public/releases/latest/download/states-update.json) · [Что изменилось](https://github.com/Leshy152/States-Server-minecraft-Public/releases/latest)

Распакуйте ZIP. В своём лаунчере создайте отдельный профиль Minecraft 1.21.1 с NeoForge 21.1.266 и Java 21. При закрытой игре скопируйте содержимое папки `minecraft` из архива в папку профиля. Запустите профиль и подключитесь по публичному адресу сервера. Войти можно в самой игре.

### Лаунчер LiWo 1.4.14 для Windows x64

**У этого EXE нет подписи Windows Authenticode.** Windows может показать предупреждение «Неизвестный издатель». **В VirusTotal есть срабатывания. Не отключайте антивирус.**

[Скачать LiWo 1.4.14 для Windows x64 (.exe)](https://github.com/Leshy152/States-Server-minecraft-Public/releases/download/states-launcher-channel/States-Launcher-1.4.14.exe)

В списке Assets также есть старые версии. Лаунчер проверяет обновления при запуске и сверяет подпись Ed25519 и SHA-256 перед установкой новой версии программы. Для обновления сборки Minecraft нажмите **Обновить**.

SHA-256 файла `States-Launcher-1.4.14.exe`

`4074a65be731524690488894c23ab4f29570e794eeb0579a80270c77e07108ec`

[Подписанный манифест с SHA-256](https://github.com/Leshy152/States-Server-minecraft-Public/releases/download/states-launcher-channel/states-launcher.json) · [Проверить хеш в VirusTotal](https://www.virustotal.com/gui/file/4074a65be731524690488894c23ab4f29570e794eeb0579a80270c77e07108ec)

Чтобы сверить файл до запуска, откройте PowerShell в папке загрузки и выполните `Get-FileHash .\States-Launcher-1.4.14.exe -Algorithm SHA256`.

<!-- /liwo-launcher -->

### Установка из репозитория

Сборка с модом polity state mod 1.3.1 для Minecraft **1.21.1** с **NeoForge 21.1.266**.

1. Склонируй репозиторий или скачай его на GitHub через **Code → Download ZIP** и распакуй.
2. Открой эту папку и запусти `Prepare-Client.bat`. Он соберёт MoreDiscs из трёх частей, сверит его SHA-256 и откроет папку `minecraft`.
3. Закрой Minecraft и скопируй **содержимое** папки `minecraft` в папку своего профиля. В корне профиля должны появиться `mods`, `config` и `kubejs`. Если обновляешь ранее установленную сборку, сначала перенеси её старую папку `mods` в резервную папку, чтобы в профиле остался один набор версий.
4. Запусти свой профиль NeoForge и подключись к серверу по адресу, который дал хозяин.

Команды и настройки игры описаны в [инструкции клиента](README-RU.txt) и [списке команд](КОМАНДЫ.txt).
