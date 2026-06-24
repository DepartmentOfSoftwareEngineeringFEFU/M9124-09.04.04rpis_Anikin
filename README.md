Работу выполнил Аникин Данил Владимирович, студент М9124 09.04.04рпис
Тема магистерской диссертации:
# «Разработка программной системы для поддержки проектирования информационных систем на основе логических моделей»

## Демонстрация работы программы
Видео демонстрация:
<img src="demo/demo.gif" width="500">

Скриншоты:
<img src="demo/demo.gif" width="500">

## Инструкция по сборке проекта AppProjectGeneration (macOS, Xcode)

1. Склонировать репозиторий

Открыть Terminal и выполнить:

```bash
git clone https://github.com/DepartmentOfSoftwareEngineeringFEFU/M9124-09.04.04rpis_Anikin.git
```

Перейти в папку проекта:

```bash
cd M9124-09.04.04rpis_Anikin
```

2. Открыть проект в Xcode

Найти файл:

```
AppProjectGeneration.xcodeproj
```

Открыть его двойным кликом
или через терминал:

```bash
open AppProjectGeneration.xcodeproj
```

3. Дождаться загрузки зависимостей

Xcode автоматически загрузит Swift Package Manager зависимости.

Если не загрузились:

* File → Packages → Resolve Package Versions

4. Выбрать устройство запуска

В Xcode сверху:

* выбрать схему **AppProjectGeneration**
* выбрать устройство **My Mac**

5. Собрать проект

Нажать:

```
Cmd + B
```

или:
Product → Build

6. Запустить проект

Нажать:

```
Cmd + R
```

или кнопку ▶ Run
