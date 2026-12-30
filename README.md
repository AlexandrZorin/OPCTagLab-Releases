# OPCTagLab

[English](#english) | [Русский](#русский)

## English

OPCTagLab is a portable, read-only OPC UA client for Windows x64. Use **Workbench** to browse server tags, read values and monitor live trends. Use **Test bench** to run a local OPC UA server with manual values, ramps, toggles and five additional waveforms. Local clients can read simulated signals and write to manual tags explicitly marked RW. Access is anonymous and unencrypted. The app never writes to the source PLC.

### Which version should I download?

**0.2.0-preview.9 remains the primary build for user testing.** User testing is still in progress. Choose this build for routine client and test bench checks.

**[Download OPCTagLab 0.2.0-preview.9 for Windows x64 (ZIP)](https://github.com/AlexandrZorin/OPCTagLab-Releases/releases/download/v0.2.0-preview.9/OPCTagLab-win-x64-0.2.0-preview.9.zip)**

[Release notes and SHA-256 checksum](https://github.com/AlexandrZorin/OPCTagLab-Releases/releases/tag/v0.2.0-preview.9) | [All releases](https://github.com/AlexandrZorin/OPCTagLab-Releases/releases) | [Test guide](TESTING-0.2.0-preview.9.en.md)

**0.3.0-preview.1 is under development.** Choose it to test help search, context-sensitive F1 and illustrations. Extract it separately and use copies of projects.

[Download 0.3.0-preview.1 for Windows x64 (ZIP)](https://github.com/AlexandrZorin/OPCTagLab-Releases/releases/download/v0.3.0-preview.1/OPCTagLab-win-x64-0.3.0-preview.1.zip) | [Release notes and SHA-256](https://github.com/AlexandrZorin/OPCTagLab-Releases/releases/tag/v0.3.0-preview.1) | [0.3 test guide](TESTING-0.3.0-preview.1.en.md)

### Getting started

1. Extract the entire ZIP into a separate folder.
2. Run `OPCTagLab.exe`. Keep the DLL files next to it. The .NET runtime is included.
3. The interface supports English and Russian. The app follows your system language and defaults to English for other languages.

### Test bench settings

On **Test bench**, select a row and open **Tag** or **Simulation** on the right. Right-click a row to open either editor in a separate window. Stop the server to change generator settings, then click **Apply**.

Click **Start simulation** to animate signals. Starting the OPC UA server alone leaves a stopped simulation idle. Chart hints explain manual values and pauses. Try Pressure and Valve in Waves.otlab.

### Offline help and layout

Press **F1** or click **?** for 10 offline topics in your interface language. Follow **Quick start** to run Pump01 without a PLC. Use **Panels** to hide or restore side panels and recent events. Drag dividers to resize them. Choose **Columns** to adjust the watch table or **Reset layout** to restore defaults.

### Feature status in 0.2.0-preview.9

| Area | Available now | Not available in this build |
|---|---|---|
| Workbench | Endpoint discovery, certificate review, browsing, one-time reads, subscriptions, automatic reconnection | Writing to the source PLC, simultaneous connections to multiple source servers |
| Monitoring | Multiple watch tables, bulk selection and removal, quality, timestamps, sparklines and detailed trends | CSV export, recording and playback |
| Test bench | Local OPC UA server, folders, tag editor, read-only tags, optional writes to manual tags with a write log | Remote clients on other PCs, encrypted or authenticated access to the test server |
| Simulation | Manual, Ramp, Toggle, Sine, Triangle, Sawtooth, Square, Random, waveform preview and reproducible noise for supported signals | Sequence, Pulse, Burst, Heartbeat, Counter, Random Walk, process response models and fault injection |
| Projects | Save connection profiles, watch tables, the active table in each profile and bench settings in `.otlab` files | Automatic connection or server startup when opening a project |
| Desktop | Portable Windows x64 build, English and Russian, dark and light themes, offline help and adjustable panels | Linux and macOS builds, help search and context-sensitive help |

#### Copying tags to the test bench

1. Read or subscribe to tags in Workbench. Keep the desired watch table active.
2. Stop the local server. In **Test bench**, select a destination folder and click **From table**. The preview lists the entire active table. Check the rows you want to copy.
3. To retain the source layout, select **Keep folders** and **Keep source NodeIds and URIs**. Resolve conflicts or use local NodeIds. Check initial values, then click **Import**.

**Supported bench types** are `Boolean`, `Int16`, `UInt16`, `Int32`, `UInt32`, `Float`, `Double` and `String`. Workbench can display other types, including `DateTime`. The bench cannot import or publish `DateTime`, `Byte`, `SByte`, `Int64`, `UInt64`, `Guid`, `ByteString`, arrays or structures as tag values.

Import creates independent tags from a snapshot. Later PLC changes do not update them. When offline, check the default values or enter your own. Saved projects can contain real equipment values.

### Try the local server

Open `Waves.otlab` in Workbench for six simulated tags or `Pump01.otlab` for the basic pump example. Projects with new generators require file format 4. Switch to Test bench, click **Start simulation**, start the server, then return to Workbench and choose **Discover** and **Connect**. Stop the server and disconnect before opening a different project. Use **Save as** to keep a copy for older builds. Both English and Russian test guides are in the ZIP.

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

### Какую версию скачать

**0.2.0-preview.9 остается основной версией для тестирования.** Проверка у пользователей продолжается. Выберите эту версию для обычных испытаний клиента и стенда.

**[Скачать OPCTagLab 0.2.0-preview.9 для Windows x64 (ZIP)](https://github.com/AlexandrZorin/OPCTagLab-Releases/releases/download/v0.2.0-preview.9/OPCTagLab-win-x64-0.2.0-preview.9.zip)**

[Описание сборки и контрольная сумма](https://github.com/AlexandrZorin/OPCTagLab-Releases/releases/tag/v0.2.0-preview.9) | [Все версии](https://github.com/AlexandrZorin/OPCTagLab-Releases/releases) | [Инструкция по проверке](TESTING-0.2.0-preview.9.ru.md)

**0.3.0-preview.1 находится в разработке.** Выберите ее, если хотите проверить поиск по справке, контекстную помощь по F1 и иллюстрации. Распакуйте в отдельную папку и используйте копии проектов.

[Скачать 0.3.0-preview.1 для Windows x64 (ZIP)](https://github.com/AlexandrZorin/OPCTagLab-Releases/releases/download/v0.3.0-preview.1/OPCTagLab-win-x64-0.3.0-preview.1.zip) | [Описание и SHA-256](https://github.com/AlexandrZorin/OPCTagLab-Releases/releases/tag/v0.3.0-preview.1) | [Инструкция для 0.3](TESTING-0.3.0-preview.1.ru.md)

### Запуск

1. Распакуйте ZIP целиком в отдельную папку.
2. Запустите `OPCTagLab.exe`. Оставьте DLL рядом с приложением. Устанавливать .NET отдельно не нужно.
3. Откройте `TESTING.ru.md` из архива для пошаговой проверки.

### Настройки стенда

На вкладке **Стенд** выберите строку и откройте **Тег** или **Симуляция** справа. Чтобы открыть настройки в отдельном окне, щелкните строку правой кнопкой мыши. Для изменения параметров генератора остановите сервер, внесите изменения и нажмите **Применить**.

Нажмите **Запустить симуляцию**, чтобы сигналы начали меняться. Запуск сервера OPC UA сам по себе не запускает симуляцию. Подсказки у графика поясняют ручной режим и паузы. Попробуйте Pressure и Valve из Waves.otlab.

### Справка и настройка окна

Нажмите **F1** или **?**, чтобы открыть 10 статей на языке интерфейса. Пройдите **Быстрый старт** с Pump01 без ПЛК. В меню **Панели** можно скрыть и вернуть боковые панели и последние события. Размеры меняются перетаскиванием границ. Выберите **Колонки** для настройки таблицы или **Сбросить раскладку** для возврата к исходному виду.

### Возможности версии 0.2.0-preview.9

| Раздел | Уже работает | В этой сборке недоступно |
|---|---|---|
| Инженерный стол | Поиск точек подключения, проверка сертификата, просмотр дерева, разовое чтение, подписки, автоматическое переподключение | Запись в исходный ПЛК, одновременное подключение к нескольким серверам-источникам |
| Наблюдение | Несколько таблиц, массовый выбор и удаление, качество, временные метки, мини-графики и подробные графики | Экспорт CSV, запись и воспроизведение истории |
| Стенд | Локальный OPC UA сервер, папки, редактор тегов, режим чтения, разрешение записи в ручные теги и журнал записи | Доступ с других ПК, шифрование и проверка учетных данных на сервере стенда |
| Симуляция | Manual, Ramp, Toggle, Sine, Triangle, Sawtooth, Square, Random, предпросмотр и воспроизводимый шум для поддерживаемых сигналов | Sequence, Pulse, Burst, Heartbeat, Counter, Random Walk, модели отклика процессов и имитация неисправностей |
| Проекты | Сохранение профилей подключения, таблиц наблюдения, выбора активной таблицы каждого профиля и настроек стенда в файле `.otlab` | Автоматическое подключение или запуск сервера при открытии проекта |
| Приложение | Портативная сборка Windows x64, русский и английский языки, темная и светлая темы, встроенная справка и настройка панелей | Сборки Linux и macOS, поиск по справке и контекстная помощь |

#### Как скопировать теги на стенд

1. На инженерном столе прочитайте теги или подпишитесь на них. Оставьте открытой нужную таблицу наблюдения.
2. Остановите локальный сервер. На вкладке **Стенд** выберите папку назначения и нажмите **Из таблицы**. В предпросмотр попадет вся активная таблица. Отметьте галочками нужные строки.
3. Для переноса исходной структуры включите **Сохранить папки** и **Исходные NodeId и URI**. Устраните конфликты или используйте локальные NodeId. Проверьте начальные значения и нажмите **Перенести**.

**Стенд поддерживает восемь типов**. Это `Boolean`, `Int16`, `UInt16`, `Int32`, `UInt32`, `Float`, `Double` и `String`. Инженерный стол может показывать и другие типы, включая `DateTime`. Стенд пока не может импортировать и публиковать значения типов `DateTime`, `Byte`, `SByte`, `Int64`, `UInt64`, `Guid`, `ByteString`, массивы и структуры целиком.

При переносе создаются независимые теги со снимком значений. Дальнейшие изменения на ПЛК не передаются на стенд. При переносе без подключения проверьте значения по умолчанию или введите свои. В сохраненный проект могут попасть реальные данные оборудования.

### Проверка локального сервера

Откройте на инженерном столе `Waves.otlab` с шестью сигналами или `Pump01.otlab` с примером насоса. Проекты с новыми генераторами используют формат 4. На вкладке "Стенд" нажмите "Запустить симуляцию" и запустите сервер. Вернитесь на инженерный стол, нажмите "Найти точки" и "Подключить". Перед открытием другого проекта остановите сервер и отключите клиент. Используйте "Сохранить как", чтобы оставить копию для предыдущей версии.

Для проверки записи остановите сервер, выберите FaultCode, включите **Разрешить запись (ReadWrite)**, задайте границы 0 и 100 и нажмите **Применить**. Запустите сервер. Запишите UInt16 из другого локального клиента и откройте **Журнал записи**. Новые и импортированные теги по умолчанию доступны для чтения.

### Работа с тегами

Если не удалось загрузить Objects, нажмите "Повторить загрузку дерева" в текущем сеансе. Проекты открываются и сохраняются в фоне. Во время сохранения подписки обновляются, а более поздние правки остаются отмеченными как несохраненные.

Отметьте теги галочками и нажмите "Прочитать один раз" для разового чтения или "Подписаться" для обновления значений. Двойной щелчок по строке открывает график за 1, 5 или 15 минут.

В таблице наблюдения используйте Shift для выделения диапазона и Ctrl для отдельных строк. Клавиша Delete удаляет выделенные строки. Кнопка "Удалить все" очищает текущую таблицу без подтверждения.

Сборки предназначены для тестирования. При высокой нагрузке возможны пропуски промежуточных значений. Не используйте приложение для контроля аварийных сигналов.

### Обратная связь

[Сообщить об ошибке](https://github.com/AlexandrZorin/OPCTagLab-Releases/issues/new). Укажите версию программы, версию Windows и шаги для воспроизведения. Обсуждения публичные. Удалите из примеров адреса оборудования, названия объектов и другие конфиденциальные данные.

В этом репозитории публикуются готовые сборки. Для запуска выбирайте архив с именем `OPCTagLab-win-x64-*.zip` в разделе Assets.
