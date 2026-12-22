# Инструкция по установке

Подробное руководство по установке, обновлению и удалению русификации Koikatsu Party BetterRepack RX20.

---

## 📋 Содержание

1. [Требования](#требования)
2. [Чистая установка](#чистая-установка)
3. [Обновление с предыдущей версии](#обновление-с-предыдущей-версии)
4. [Создание резервной копии](#создание-резервной-копии)
5. [Удаление русификации](#удаление-русификации)
6. [Восстановление оригинальных файлов](#восстановление-оригинальных-файлов)
7. [Устранение распространённых ошибок](#устранение-распространённых-ошибок)
8. [Проверка установки](#проверка-установки)

---

## ✅ Требования

| Компонент | Версия | Примечание |
|-----------|--------|------------|
| **Игра** | Koikatsu Party BetterRepack RX20 | 2023-11-18 от ScrewThisNoise |
| **BepInEx** | 5.4.22.0 | Входит в репак, **не обновляйте** |
| **XUnity.AutoTranslator** | 5.3.0 | Входит в репак |
| **KK_TextResourceRedirector** | 1.4.4 | Входит в репак |
| **Свободное место** | ~150 MB | Для папки перевода |

> ⚠️ **Важно:** Русификация **только для RX20**. На RX19, RX21, Steam vanilla, Koikatsu Sunshine — не будет работать или сломает игру.

---

## 📥 Чистая установка

### Способ 1: Через архив (рекомендуется)

1. **Скачайте** последний релиз: `Koikatsu_RU_RX20_v2.0.0.zip` из [Releases](../../releases/latest)
2. **Распакуйте** архив (7-Zip, WinRAR, встроенный в Windows)
3. **Перейдите** в папку игры:
   ```
   D:\[ScrewThisNoise] Koikatsu BetterRepack RX20\
   ```
4. **Откройте** папку `BepInEx\Translation\`
5. **Удалите** содержимое папки `ru` (если существует) или саму папку `ru`
6. **Скопируйте** папку `ru` из распакованного архива в `BepInEx\Translation\`
7. **Запустите** `InitSetting.exe` в папке игры
8. В открывшемся окне выберите:
   - **Language**: `Russian (ru)`
   - Нажмите **Save** / **Применить**
9. **Запустите игру** через `Koikatsu Party.exe` или лаунчер репака

### Способ 2: Прямое копирование (если уже есть папка `ru`)

```cmd
REM 1. Бэкап текущего перевода (опционально)
robocopy "D:\[ScrewThisNoise] Koikatsu BetterRepack RX20\BepInEx\Translation\ru" "D:\Backup\ru_old" /E

REM 2. Очистка целевой папки
rmdir /s /q "D:\[ScrewThisNoise] Koikatsu BetterRepack RX20\BepInEx\Translation\ru"

REM 3. Копирование новой версии
xcopy /E /I /H /K /Y "D:\Path\To\Extracted\Koikatsu_RU_RX20_v2.0.0\ru" "D:\[ScrewThisNoise] Koikatsu BetterRepack RX20\BepInEx\Translation\ru"
```

---

## 🔄 Обновление с предыдущей версии

### Автоматическое (через архив)
1. Сделайте **бэкап** текущей папки `ru` (см. раздел ниже)
2. **Полностью удалите** содержимое `BepInEx\Translation\ru`
3. Установите новую версию как [чистую установку](#чистая-установка)
4. Запустите `InitSetting.exe` и выберите язык заново

### Почему нельзя просто «наложить сверху»?
- Старые ключи могут конфликтовать с новыми
- Удалённые в новой версии строки останутся
- Порядок загрузки плагинами может измениться
- **Полная замена гарантирует чистоту**

---

## 💾 Создание резервной копии

### Ручной способ (перед любыми изменениями)

```cmd
REM Создаёт бэкап с меткой времени
set DATESTAMP=%DATE:~-4%%DATE:~3,2%%DATE:~0,2%_%TIME:~0,2%%TIME:~3,2%
set DATESTAMP=%DATESTAMP: =0%
robocopy "D:\[ScrewThisNoise] Koikatsu BetterRepack RX20\BepInEx\Translation\ru" "D:\[ScrewThisNoise] Koikatsu BetterRepack RX20\backup\ru_backup_%DATESTAMP%" /E /COPY:DAT
```

### Автоматический (PowerShell)

```powershell
# Сохраните как backup_translation.ps1 и запустите от администратора
$gamePath = "D:\[ScrewThisNoise] Koikatsu BetterRepack RX20"
$source = Join-Path $gamePath "BepInEx\Translation\ru"
$backupRoot = Join-Path $gamePath "backup"
$timestamp = Get-Date -Format "yyyyMMdd_HHmmss"
$dest = Join-Path $backupRoot "ru_backup_$timestamp"

if (-not (Test-Path $source)) {
    Write-Error "Папка перевода не найдена: $source"
    exit 1
}

if (-not (Test-Path $backupRoot)) {
    New-Item -ItemType Directory -Path $backupRoot | Out-Null
}

Write-Host "Создание бэкапа: $dest"
Copy-Item -Path $source -Destination $dest -Recurse -Force
Write-Host "Готово. Файлов: $(Get-ChildItem $dest -Recurse -File).Count"
```

### Проверка бэкапа

```cmd
REM Сравнение количества файлов
dir /s /b "D:\[ScrewThisNoise] Koikatsu BetterRepack RX20\BepInEx\Translation\ru\*.txt" | find /c /v ""
dir /s /b "D:\[ScrewThisNoise] Koikatsu BetterRepack RX20\backup\ru_backup_XXX\*.txt" | find /c /v ""

REM PNG
dir "D:\[ScrewThisNoise] Koikatsu BetterRepack RX20\BepInEx\Translation\ru\Texture\*.png" /b | find /c /v ""
dir "D:\[ScrewThisNoise] Koikatsu BetterRepack RX20\backup\ru_backup_XXX\Texture\*.png" /b | find /c /v ""
```

Ожидаемые значения для v2.0.0:
- **translation.txt**: 14 281
- **PNG**: 309
- **Text файлы**: 29

---

## 🗑 Удаление русификации

### Полное удаление (возврат к английскому/японскому)

```cmd
REM 1. Бэкап на случай передумаете
robocopy "D:\[ScrewThisNoise] Koikatsu BetterRepack RX20\BepInEx\Translation\ru" "D:\[ScrewThisNoise] Koikatsu BetterRepack RX20\backup\ru_removed_%DATESTAMP%" /E

REM 2. Удаление папки перевода
rmdir /s /q "D:\[ScrewThisNoise] Koikatsu BetterRepack RX20\BepInEx\Translation\ru"

REM 3. Запуск InitSetting.exe и выбор English / Japanese
```

### Временное отключение (без удаления файлов)

1. Переименуйте папку:
   ```cmd
   ren "D:\[ScrewThisNoise] Koikatsu BetterRepack RX20\BepInEx\Translation\ru" "ru_disabled"
   ```
2. Запустите `InitSetting.exe` → выберите English
3. Для возврата: переименуйте обратно в `ru` и выберите Russian в InitSetting

---

## ♻️ Восстановление оригинальных файлов

Если русификация сломала игру или вы хотите вернуть заводской перевод:

### Вариант 1: Из бэкапа (если делали перед установкой)
```cmd
rmdir /s /q "D:\[ScrewThisNoise] Koikatsu BetterRepack RX20\BepInEx\Translation\ru"
robocopy "D:\[ScrewThisNoise] Koikatsu BetterRepack RX20\backup\ru_RC2_PreInstall" "D:\[ScrewThisNoise] Koikatsu BetterRepack RX20\BepInEx\Translation\ru" /E
```

### Вариант 2: Переустановка репака (гарантированно чисто)
1. Удалите игру полностью
2. Скачайте и установите BetterRepack RX20 заново
3. Не устанавливайте русификацию

### Вариант 3: Проверка целостности через TranslationHelper
1. Запустите игру
2. Откройте консоль TranslationHelper (`Ctrl+Shift+T` или через меню модов)
3. Нажмите **Clear Cache** / **Rebuild Translation Cache**
4. Перезапустите игру

---

## 🔧 Устранение распространённых ошибок

| Проблема | Причина | Решение |
|----------|---------|---------|
| **Игра на английском/японском** | Язык не выбран в InitSetting | Запустите `InitSetting.exe` → Russian (ru) → Save |
| **Квадратики вместо текста** | Шрифт не поддерживает кириллицу | В `AutoTranslatorConfig.ini`: `OverrideFont=Times New Roman` (уже настроено) |
| **Перевод не применяется** | Кэш старого перевода | TranslationHelper → Clear Cache → перезапуск |
| **Вылет при загрузке** | Конфликт плагинов / битой кэш | Удалите `BepInEx\Translation\ru\` → переустановите русификацию |
| **Часть интерфейса не переведена** | XUA не перехватил текст | Проверьте `AutoTranslatorConfig.ini`: `Language=ru`, `FromLanguage=ja` |
| **H-диалоги на японском** | KK_TextResourceRedirector не загружен | Проверьте BepInEx логи: должен быть `[Info :Text Resource Redirector] ... 8 handlers enabled` |
| **Текстуры не переведены** | ResourceRedirector не работает | Проверьте `ResourceRedirector.PreferredStoragePath=Translation\{Lang}\RedirectedResources` |
| **InitSetting.exe не запускается** | Нет .NET / блокировка антивирусом | Запустите от администратора, добавьте в исключения |

### Очистка кэша перевода (решает 90% проблем)

```cmd
REM 1. Остановка игры если запущена
taskkill /f /im "Koikatsu Party.exe" 2>nul

REM 2. Удаление кэшей XUnity
rmdir /s /q "D:\[ScrewThisNoise] Koikatsu BetterRepack RX20\BepInEx\Translation\ru\TranslationCache" 2>nul
rmdir /s /q "D:\[ScrewThisNoise] Koikatsu BetterRepack RX20\BepInEx\Translation\ru\__cache__" 2>nul

REM 3. TranslationHelper (если установлен) — через меню мода в игре
REM Или удалите файл кэша вручную:
del /q "D:\[ScrewThisNoise] Koikatsu BetterRepack RX20\BepInEx\Translation\ru\*.cache" 2>nul

REM 4. Перезапуск игры
```

---

## ✅ Проверка установки

### Быстрая проверка (в игре)

1. Запустите игру
2. Откройте **Character Maker** → проверьте русские подсказки
3. Зайдите в **H-сцену** с любой девочкой → проверьте диалоги
4. Откройте **Menu / Settings** → все пункты на русском
5. Проверьте **подсказки при наведении** (Tooltip) — должны быть на русском

### Техническая проверка (файлы)

```cmd
REM Количество файлов перевода
dir /s /b "D:\[ScrewThisNoise] Koikatsu BetterRepack RX20\BepInEx\Translation\ru\RedirectedResources\assets\abdata\*.txt" | find /c /v ""
REM Ожидается: 14281

REM PNG текстуры
dir "D:\[ScrewThisNoise] Koikatsu BetterRepack RX20\BepInEx\Translation\ru\Texture\*.png" /b | find /c /v ""
REM Ожидается: 309

REM Text файлы
dir /s /b "D:\[ScrewThisNoise] Koikatsu BetterRepack RX20\BepInEx\Translation\ru\Text\*.txt" | find /c /v ""
REM Ожидается: 29 (37 файлов, некоторые пустые)

REM Проверка плейсхолдеров (пример)
findstr /r "\[Pあだ名\]" "D:\[ScrewThisNoise] Koikatsu BetterRepack RX20\BepInEx\Translation\ru\RedirectedResources\assets\abdata\adv\scenario\c12\00\89\translation.txt"
REM Должен найти вхождения
```

### Проверка логов

```cmd
type "D:\[ScrewThisNoise] Koikatsu BetterRepack RX20\BepInEx\LogOutput.log" | findstr /i "AutoTranslator\|Text Resource Redirector\|Language"
```

Ожидаемые строки:
```
[Info   :XUnity.Common] Loaded XUnity.AutoTranslator into Unity [5.6.2f1] game.
[Info   :Text Resource Redirector] IllusionMods.ExcelDataHandler enabled
[Info   :Text Resource Redirector] IllusionMods.ScenarioDataHandler enabled
[Info   :Text Resource Redirector] IllusionMods.TextAssetTableHandler enabled
[Info   :Text Resource Redirector] IllusionMods.ChaListDataHandler enabled
[Info   :Text Resource Redirector] IllusionMods.NickNameHandler enabled
[Info   :Text Resource Redirector] IllusionMods.MapInfoHandler enabled
[Info   :Text Resource Redirector] IllusionMods.EventInfoHandler enabled
[Info   :Text Resource Redirector] IllusionMods.MakerCustomDataHandler enabled
```

---

## 📞 Поддержка

Если инструкция не помогла:

1. Проверьте [FAQ](FAQ.md)
2. Поищите в [Issues](../../issues)
3. Создайте новый Issue с:
   - Версией репака (`RX20`)
   - Скриншотом проблемы
   - `LogOutput.log` (последние 100 строк)
   - Описанием того, что делали

---

**Удачной игры на русском!** 🎮🇷🇺