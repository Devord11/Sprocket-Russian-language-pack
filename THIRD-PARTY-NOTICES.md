# Сторонние компоненты

Готовый ZIP-архив из раздела Releases содержит **неизменённые** файлы следующих проектов
(кроме отдельно оговорённого Il2CppInterop):

| Компонент | Версия | Лицензия* | Источник |
|---|---|---|---|
| BepInEx (Unity IL2CPP, win-x64) | 6.0.0-be.788 | LGPL-2.1 | https://github.com/BepInEx/BepInEx |
| XUnity.AutoTranslator (только ядро, без `Translators/`) + ResourceRedirector | 5.6.4 | MIT | https://github.com/bbepis/XUnity.AutoTranslator |
| Il2CppInterop.Runtime (исправленная сборка) | 1.5.3 | LGPL-3.0 | https://github.com/BepInEx/Il2CppInterop |
| Unity base libraries | 6000.3.21 | — | https://unity.bepinex.dev/libraries/6000.3.21.zip |

\* Лицензии указаны по состоянию на момент подготовки релиза. Актуальный текст
лицензий смотрите в репозиториях проектов, ссылки выше.

Контрольные суммы SHA-256 исходных архивов, из которых собирается релиз,
записаны в `tools/build_release.py`.

## Онлайн-переводчики

Из XUnity.AutoTranslator в релизе оставлено только ядро для офлайн-перевода по словарю
`main.txt`. Модули онлайн-переводчиков (папка `Translators/`: Google, Bing, DeepL, Yandex,
Baidu и др.) в архив не включаются, настройки `Endpoint` в конфигурации пусты:
в интернет ничего не отправляется.

## Исправленный Il2CppInterop.Runtime.dll

Штатный `BepInEx/core/Il2CppInterop.Runtime.dll` из BepInEx 6.0.0-be.788 падает при
запуске на Unity 6000.3. В релизе лежит сборка из тех же официальных исходников
(Il2CppInterop 1.5.3), в которой закомментированы два вызова установки хуков:
`GetTypeInfoFromTypeDefinitionIndexHook.ApplyHook()` и `GetFieldDefaultValueHook.ApplyHook()`
(`Il2CppInterop.Runtime/Injection/InjectorHelpers.cs`). Диф — в
`tools/patched/il2cppinterop-1.5.3-disable-hooks.patch`, готовая DLL — в
`tools/patched/Il2CppInterop.Runtime.dll`.

## Шрифт

Шрифтовой бандл `arialuni_sdf_u6000` из XUnity.AutoTranslator в репозитории и релизе
не используется: игре не требуется резервный шрифт для кириллицы.

## Sprocket

Sprocket — игра Hamish Dunn. Этот проект — неофициальный фанатский перевод,
не связан с разработчиком и не одобрен им.
