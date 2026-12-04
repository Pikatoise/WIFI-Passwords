<p align="center"><a href="README.md">English</a> | <strong>Русский</strong></p>

<h1 align="center">WI-FI Passwords</h1>
<p align="center">Утилита для просмотра сохранённых данных Wi-Fi с русским интерфейсом для Windows.</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/Code_license-MIT-64748B?style=flat-square" alt="Лицензия кода: MIT"></a>
  <img src="https://img.shields.io/badge/.NET_Framework-4.8-512BD4?style=flat-square" alt=".NET Framework 4.8">
</p>

<p align="center"><a href="#возможности">Возможности</a> · <a href="#быстрый-старт">Быстрый старт</a> · <a href="#лицензия">Лицензия</a></p>

<p align="center"><img src="docs/assets/screenshots/main-window-demo.png" width="480" alt="Главное окно WI-FI Passwords с пятью демонстрационными сетями и их ключами"></p>

*Главное окно с примером отображения сетей и их ключей.*

## О проекте

WI-FI Passwords — небольшое приложение на C#, которое при запуске читает локальные профили Wi-Fi в Windows. Оно показывает сохранённые названия сетей и доступные ключи в одном окне. Разбор данных рассчитан на русскоязычный вывод системных команд Windows.

## Возможности

- Показывает названия сохранённых сетей и их доступные ключи в таблице только для чтения.
- Загружает локальные данные при открытии окна.

## Технологии

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=cs,dotnet&amp;theme=dark">
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=cs,dotnet&amp;theme=light">
  <img src="https://skillicons.dev/icons?i=cs,dotnet&amp;theme=light" alt="C#, .NET Framework 4.8, Windows Forms">
</picture>

## Быстрый старт

Для сборки из исходников нужны 64-разрядная Windows, Git и Visual Studio с рабочей нагрузкой **«Разработка классических приложений .NET»** и **пакетом нацеливания .NET Framework 4.8**. Выполните команды в Developer PowerShell для Visual Studio.

```powershell
git clone https://github.com/Pikatoise/WIFI-Passwords.git
cd WIFI-Passwords
msbuild '.\WI-FI Passwords.sln' /t:Rebuild /p:Configuration=Release
```

После сборки появится `Wifi Passwords\bin\Release\Wifi Passwords.exe`. Штатная программа обращается к сохранённым профилям Wi-Fi сразу при запуске. Проверены сборка и пустое окно, показанное выше.

## Лицензия

Оригинальный исходный код распространяется по [лицензии MIT](LICENSE). Значок [Wifi symbol circle](https://icon-icons.com/icon/wifi-symbol-circle/56446) создал SimpleIcon. Он доступен по лицензии [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Для `Resources/Icon.bmp` в репозитории отдельная лицензия не указана.

<p align="center"><a href="https://github.com/Pikatoise"><img src="https://avatars.githubusercontent.com/u/89105378?v=4" width="48" alt="Pikatoise"></a></p>
<p align="center"><strong>Pikatoise</strong> · <a href="https://github.com/Pikatoise">GitHub</a></p>
