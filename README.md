<p align="center"><strong>English</strong> | <a href="README.ru.md">Русский</a></p>

<h1 align="center">WI-FI Passwords</h1>
<p align="center">A Russian-language Windows utility for viewing saved Wi-Fi information.</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/Code_license-MIT-64748B?style=flat-square" alt="Code license: MIT"></a>
  <img src="https://img.shields.io/badge/.NET_Framework-4.8-512BD4?style=flat-square" alt=".NET Framework 4.8">
</p>

<p align="center"><a href="#features">Features</a> · <a href="#getting-started">Getting started</a> · <a href="#license">License</a></p>

<p align="center"><img src="docs/assets/screenshots/main-window-demo.png" width="480" alt="WI-FI Passwords main window showing five example networks and their keys"></p>

*The main window with an example of displaying networks and their keys.*

## Overview

WI-FI Passwords is a small C# desktop app that reads local Windows Wi-Fi profiles at startup. It presents saved network names and available keys in a single window. Parsing depends on Russian-language Windows command output.

## Features

- Shows saved network names and their available keys in a read-only table.
- Loads local data when the window opens.

## Tech Stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=cs,dotnet&amp;theme=dark">
  <source media="(prefers-color-scheme: light)" srcset="https://skillicons.dev/icons?i=cs,dotnet&amp;theme=light">
  <img src="https://skillicons.dev/icons?i=cs,dotnet&amp;theme=light" alt="C#, .NET Framework 4.8, Windows Forms">
</picture>

## Getting Started

To build from source, use 64-bit Windows, Git, and Visual Studio with the **.NET desktop development** workload and **.NET Framework 4.8 targeting pack**. Run the following in Visual Studio Developer PowerShell.

```powershell
git clone https://github.com/Pikatoise/WIFI-Passwords.git
cd WIFI-Passwords
msbuild '.\WI-FI Passwords.sln' /t:Rebuild /p:Configuration=Release
```

The build produces `Wifi Passwords\bin\Release\Wifi Passwords.exe`. The standard executable accesses saved Wi-Fi profiles immediately at startup. The verification covered the build and the empty UI shown above.

## License

The original source code is licensed under the [MIT License](LICENSE). The bundled [Wifi symbol circle icon](https://icon-icons.com/icon/wifi-symbol-circle/56446) is by SimpleIcon and is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The repository gives no separate license for `Resources/Icon.bmp`.

<p align="center"><a href="https://github.com/Pikatoise"><img src="https://avatars.githubusercontent.com/u/89105378?v=4" width="48" alt="Pikatoise"></a></p>
<p align="center"><strong>Pikatoise</strong> · <a href="https://github.com/Pikatoise">GitHub</a></p>
