# OPCTagLab

[English](#english) | [Русский](#русский)

## English

OPCTagLab is a portable, read-only OPC UA client for Windows x64. Use **Workbench** to browse server tags, read values and monitor live trends. Use **Test bench** to run a local OPC UA server with manual values, ramps, toggles and five new waveforms. Local clients can read simulated signals and write to manual tags explicitly marked RW. Access is anonymous and unencrypted. The app never writes to the source PLC.

### Download

**[Download OPCTagLab 0.2.0-preview.7 for Windows x64 (ZIP)](https://github.com/AlexandrZorin/OPCTagLab-Releases/releases/download/v0.2.0-preview.7/OPCTagLab-win-x64-0.2.0-preview.7.zip)**

[Release notes and SHA-256 checksum](https://github.com/AlexandrZorin/OPCTagLab-Releases/releases/tag/v0.2.0-preview.7) | [All releases](https://github.com/AlexandrZorin/OPCTagLab-Releases/releases) | [Test guide](TESTING-0.2.0-preview.7.en.md)

1. Extract the entire ZIP into a separate folder.
2. Run `OPCTagLab.exe`. Keep the DLL files next to it. The .NET runtime is included.
3. The interface supports English and Russian. The app follows your system language and defaults to English for other languages.

### Try the local server

Open `Waves.otlab` in Workbench for six simulated tags or `Pump01.otlab` for the basic pump example. Projects with new generators require file format 4. Switch to Test bench, start the server, then return to Workbench and choose **Discover** and **Connect**. Stop the server and disconnect before opening a different project. Use **Save as** to keep a copy for older builds. Both English and Russian test guides are in the ZIP.

To try writes, stop the test server, select FaultCode, enable **Allow writes (ReadWrite)**, choose limits 0 and 100 and click **Apply**. Restart the server. Write a UInt16 from another local client and check **Write log**. New and imported tags are read-only by default.

### Working with tags

If browsing Objects fails, click **Retry loading tree** in the same session. Projects open and save in the background. While saving, subscriptions stay active and later edits remain marked as unsaved.

Check the boxes next to the tags you want. Choose **Read once** for a single reading or **Subscribe** for live updates. Double-click a row to view a 1, 5 or 15 minute trend.

In the watch table, hold **Shift** to select a range or **Ctrl** to select individual rows. Press **Delete** to remove the selected rows. **Remove all** clears the current table immediately without asking for confirmation.

These previews are for testing. Under heavy load, the client may miss intermediate values. Do not rely on it for alarm monitoring.

### Feedback

[Report a bug](https://github.com/AlexandrZorin/OPCTagLab-Releases/issues/new). Include the app version, Windows version and steps to reproduce the issue. Reports are public. Remove equipment addresses, site names and other confidential details before posting.

This repository hosts ready-to-run builds. Under **Assets**, choose the file named `OPCTagLab-win-x64-*.zip`.

## Русский

Портативное приложение для Windows x64. Инженерный стол подключается к серверам OPC UA в режиме чтения. На вкладке "Стенд" можно запустить локальный OPC UA сервер с ручными значениями и генераторами Ramp, Toggle, Sine, Triangle, Sawtooth, Square и Random. Другие клиенты на этом ПК могут читать сигналы стенда и менять ручные теги с явным разрешением RW. Доступ анонимный, без шифрования. Приложение не записывает данные в ПЛК.

## Скачать

**[Скачать OPCTagLab 0.2.0-preview.7 для Windows x64 (ZIP)](https://github.com/AlexandrZorin/OPCTagLab-Releases/releases/download/v0.2.0-preview.7/OPCTagLab-win-x64-0.2.0-preview.7.zip)**

[Описание сборки и контрольная сумма](https://github.com/AlexandrZorin/OPCTagLab-Releases/releases/tag/v0.2.0-preview.7) | [Все версии](https://github.com/AlexandrZorin/OPCTagLab-Releases/releases) | [Инструкция по проверке](TESTING-0.2.0-preview.7.ru.md)

1. Распакуйте ZIP целиком в отдельную папку.
2. Запустите `OPCTagLab.exe`. Оставьте DLL рядом с приложением. Устанавливать .NET отдельно не нужно.
3. Откройте `TESTING.ru.md` из архива для пошаговой проверки.

### Проверка локального сервера

Откройте на инженерном столе `Waves.otlab` с шестью сигналами или `Pump01.otlab` с примером насоса. Проекты с новыми генераторами используют формат 4. На вкладке "Стенд" запустите сервер. Вернитесь на инженерный стол, нажмите "Найти точки" и "Подключить". Перед открытием другого проекта остановите сервер и отключите клиент. Используйте "Сохранить как", чтобы оставить копию для предыдущей версии.

Для проверки записи остановите сервер, выберите FaultCode, включите **Разрешить запись (ReadWrite)**, задайте границы 0 и 100 и нажмите **Применить**. Запустите сервер. Запишите UInt16 из другого локального клиента и откройте **Журнал записи**. Новые и импортированные теги по умолчанию доступны для чтения.

## Работа с тегами

Если не удалось загрузить Objects, нажмите "Повторить загрузку дерева" в текущем сеансе. Проекты открываются и сохраняются в фоне. Во время сохранения подписки обновляются, а более поздние правки остаются отмеченными как несохраненные.

Отметьте теги галочками и нажмите "Прочитать один раз" для разового чтения или "Подписаться" для обновления значений. Двойной щелчок по строке открывает график за 1, 5 или 15 минут.

В таблице наблюдения используйте Shift для выделения диапазона и Ctrl для отдельных строк. Клавиша Delete удаляет выделенные строки. Кнопка "Удалить все" очищает текущую таблицу без подтверждения.

Сборки предназначены для тестирования. При высокой нагрузке возможны пропуски промежуточных значений. Не используйте приложение для контроля аварийных сигналов.

## Обратная связь

[Сообщить об ошибке](https://github.com/AlexandrZorin/OPCTagLab-Releases/issues/new). Укажите версию программы, версию Windows и шаги для воспроизведения. Обсуждения публичные. Удалите из примеров адреса оборудования, названия объектов и другие конфиденциальные данные.

В этом репозитории публикуются готовые сборки. Для запуска выбирайте архив с именем `OPCTagLab-win-x64-*.zip` в разделе Assets.
