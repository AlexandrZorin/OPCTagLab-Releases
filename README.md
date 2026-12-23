# OPCTagLab

[English](#english) | [Русский](#русский)

## English

OPCTagLab is a portable, read-only OPC UA client for Windows x64. Use **Workbench** to browse server tags, read values and monitor live trends. You can also try **Test bench** with simulated signals without connecting to a PLC.

### Download

**[Download OPCTagLab 0.1.0-preview.12 for Windows x64 (ZIP)](https://github.com/AlexandrZorin/OPCTagLab-Releases/releases/download/v0.1.0-preview.12/OPCTagLab-win-x64-0.1.0-preview.12.zip)**

[Release notes and SHA-256 checksum](https://github.com/AlexandrZorin/OPCTagLab-Releases/releases/tag/v0.1.0-preview.12) | [All releases](https://github.com/AlexandrZorin/OPCTagLab-Releases/releases) | [Five-minute test guide](TESTING.en.md)

1. Extract the entire ZIP into a separate folder.
2. Run `OPCTagLab.exe`. Keep the DLL files next to it. The .NET runtime is included.
3. The interface supports English and Russian. The app follows your system language and defaults to English for other languages.

### Working with tags

Check the boxes next to the tags you want. Choose **Read once** for a single reading or **Subscribe** for live updates. Double-click a row to view a 1, 5 or 15 minute trend.

In the watch table, hold **Shift** to select a range or **Ctrl** to select individual rows. Press **Delete** to remove the selected rows. **Remove all** clears the current table immediately without asking for confirmation.

These previews are for testing. Under heavy load, the client may miss intermediate values. Do not rely on it for alarm monitoring.

### Feedback

[Report a bug](https://github.com/AlexandrZorin/OPCTagLab-Releases/issues/new). Include the app version, Windows version and steps to reproduce the issue. Reports are public. Remove equipment addresses, site names and other confidential details before posting.

This repository hosts ready-to-run builds. Under **Assets**, choose the file named `OPCTagLab-win-x64-*.zip`.

## Русский

Портативное приложение для Windows x64. Инженерный стол подключается к серверам OPC UA в режиме чтения. На вкладке "Стенд" можно изучить интерфейс на демонстрационных сигналах без подключения к ПЛК.

## Скачать

**[Скачать OPCTagLab 0.1.0-preview.12 для Windows x64 (ZIP)](https://github.com/AlexandrZorin/OPCTagLab-Releases/releases/download/v0.1.0-preview.12/OPCTagLab-win-x64-0.1.0-preview.12.zip)**

[Описание сборки и контрольная сумма](https://github.com/AlexandrZorin/OPCTagLab-Releases/releases/tag/v0.1.0-preview.12) | [Все версии](https://github.com/AlexandrZorin/OPCTagLab-Releases/releases)

1. Распакуйте ZIP целиком в отдельную папку.
2. Запустите `OPCTagLab.exe`. Оставьте DLL рядом с приложением. Устанавливать .NET отдельно не нужно.
3. Откройте `TESTING.ru.md` из архива для пошаговой проверки.

## Работа с тегами

Отметьте теги галочками и нажмите "Прочитать один раз" для разового чтения или "Подписаться" для обновления значений. Двойной щелчок по строке открывает график за 1, 5 или 15 минут.

В таблице наблюдения используйте Shift для выделения диапазона и Ctrl для отдельных строк. Клавиша Delete удаляет выделенные строки. Кнопка "Удалить все" очищает текущую таблицу без подтверждения.

Сборки предназначены для тестирования. При высокой нагрузке возможны пропуски промежуточных значений. Не используйте приложение для контроля аварийных сигналов.

## Обратная связь

[Сообщить об ошибке](https://github.com/AlexandrZorin/OPCTagLab-Releases/issues/new). Укажите версию программы, версию Windows и шаги для воспроизведения. Обсуждения публичные. Удалите из примеров адреса оборудования, названия объектов и другие конфиденциальные данные.

В этом репозитории публикуются готовые сборки. Для запуска выбирайте архив с именем `OPCTagLab-win-x64-*.zip` в разделе Assets.