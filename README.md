<p align="center">
  <img src="docs/duo1.svg" width="88" alt="PinkSwitch">
</p>

# PinkSwitch

<p align="center">
  <a href="#ru">Русский</a> · <a href="#en">English</a>
</p>

<p align="center">
  <img src="docs/hud.png" width="640" alt="Капсула PinkSwitch под чёлкой Mac показывает RU / PinkSwitch capsule under the Mac notch showing RU">
</p>

<p align="center">
  <img src="docs/duo.gif" width="640" alt="Капсула PinkSwitch под чёлкой Mac переключает EN и RU / PinkSwitch capsule under the Mac notch switching EN and RU">
</p>

<p align="center">Короткое нажатие правого Option меняет раскладку. Капсула «Магнит» показывает RU или EN.<br>A short tap of the right Option key switches layout. The Magnet capsule shows RU or EN.</p>

---

<a id="ru"></a>

## Русский

Короткое нажатие правого Option переключает RU ↔ EN. Если удерживать клавишу, привычные сочетания продолжают работать. Цвет и длительность капсулы настраиваются через шарик в строке меню. При переключении звучит фирменный щелчок PinkSwitch.

**[Скачать PinkSwitch 2.1.5 для тестирования](https://github.com/koskov-space/PinkSwitch-Releases/releases/download/v2.1.5/PinkSwitch-2.1.5-Drag.dmg)** · macOS 12+ · Intel и Apple Silicon

### Важно перед установкой

Это предварительная сборка с локальной подписью без Apple Developer ID, нотариализации и Hardened Runtime. macOS может заблокировать запуск. Не отключайте защиту Mac. Программа запрашивает системное разрешение «Универсальный доступ», чтобы замечать короткое нажатие правого Option. Вводимый текст не сохраняется. После обновления может понадобиться повторное разрешение.

### Установка

1. Откройте DMG, перетащите PinkSwitch в «Программы» и извлеките образ.
2. Откройте PinkSwitch из папки «Программы». Если macOS остановит запуск, разрешите его кнопкой «Всё равно открыть» — шаги ниже.
3. Выдайте разрешение «Универсальный доступ», настройте обе раскладки и проверьте переключение правым Option.

### Если macOS не открывает PinkSwitch

Так бывает с тестовой сборкой без Developer ID и нотариализации. Защиту Mac отключать не нужно.

1. Откройте PinkSwitch из «Программ» и закройте предупреждение. Не перемещайте приложение в Корзину.
2. Откройте меню Apple → «Системные настройки» → «Конфиденциальность и безопасность».
3. Прокрутите вниз до раздела «Безопасность». Если видите кнопку «Открыть», нажмите её. Затем нажмите «Всё равно открыть» рядом с сообщением о PinkSwitch.
4. Введите пароль Mac и подтвердите «Открыть».

Кнопка «Всё равно открыть» появляется примерно на час после попытки запуска. Если её нет, снова откройте PinkSwitch и вернитесь в настройки.

На macOS 15 Sequoia и новее правый клик по приложению → «Открыть» больше не снимает эту блокировку. Нужен путь через «Конфиденциальность и безопасность».

### Разрешение «Универсальный доступ»

PinkSwitch перехватывает короткое нажатие правого Option и переключает раскладку. Поэтому macOS просит разрешение «Универсальный доступ»: без него система не даст приложению увидеть эту клавишу. PinkSwitch работает офлайн и без телеметрии. В сеть он ходит только когда Sparkle проверяет обновления на GitHub.

1. При первом запуске нажмите «Открыть Системные настройки» в запросе macOS. Если запроса не было, откройте «Системные настройки» → «Конфиденциальность и безопасность» → «Универсальный доступ».
2. Включите PinkSwitch в списке и подтвердите паролем Mac.
3. Если приложения нет в списке, нажмите «+», выберите PinkSwitch в папке «Программы» и включите его.
4. Если macOS попросит, перезапустите PinkSwitch. Затем коротко нажмите правый Option и проверьте смену раскладки.

### После обновления

После обновления через Sparkle macOS может снова попросить «Универсальный доступ». Откройте «Системные настройки» → «Конфиденциальность и безопасность» → «Универсальный доступ» и снова включите PinkSwitch. Если переключатель уже включён, а Option не работает, выключите его и включите снова. Если записи нет или она не помогает, удалите PinkSwitch из списка кнопкой «−» и добавьте приложение заново.

### Обновления

Версия 2.0.x требует ручной установки 2.1.5. По умолчанию PinkSwitch проверяет обновления раз в сутки. Версия 2.1.5 учитывает сохранённую настройку. Проверку можно запустить вручную из меню или настроек. Установка требует подтверждения.

Это тестовый канал. Подписи Sparkle защищают ленту и архив обновления. ZIP предназначен для Sparkle, для первой установки выберите DMG.

[Сайт PinkSwitch](https://koskov-space.github.io/PinkSwitch-Releases/) автоматически обновляется из папки docs в ветке main.

---

<a id="en"></a>

## English

A short tap of the right Option key switches RU ↔ EN. Hold the key and your usual shortcuts still work. Capsule color and duration can be changed from the ball in the menu bar. Layout switches play the original PinkSwitch click.

**[Download PinkSwitch 2.1.5 for testing](https://github.com/koskov-space/PinkSwitch-Releases/releases/download/v2.1.5/PinkSwitch-2.1.5-Drag.dmg)** · macOS 12+ · Intel and Apple Silicon

### Before you install

This is a preview build with a local signature and without Apple Developer ID, notarization, or Hardened Runtime. macOS may block the first launch. Do not turn off Mac protection. The app asks for the Accessibility permission so it can notice a short tap of the right Option key. Typed text is not saved. After an update, macOS may ask for the permission again.

### Install

1. Open the DMG, drag PinkSwitch into Applications, then eject the disk image.
2. Open PinkSwitch from Applications. If macOS blocks the launch, allow it with Open Anyway — steps below.
3. Grant Accessibility, set up both layouts, and check switching with the right Option key.

### If macOS will not open PinkSwitch

This is expected for a test build without Developer ID and notarization. You do not need to turn off Mac protection.

1. Open PinkSwitch from Applications and close the warning. Do not move the app to the Trash.
2. Open the Apple menu → System Settings → Privacy & Security.
3. Scroll down to Security. If you see Open, click it. Then click Open Anyway next to the PinkSwitch message.
4. Enter your Mac password and confirm Open.

The Open Anyway button stays available for about an hour after the blocked launch. If it is missing, open PinkSwitch again and return to Settings.

On macOS 15 Sequoia and later, right-click → Open no longer clears this block. Use Privacy & Security.

### Accessibility permission

PinkSwitch listens for a short tap of the right Option key and switches the layout. macOS asks for Accessibility because the app cannot see that key without it. PinkSwitch works offline and has no telemetry. It goes online only when Sparkle checks GitHub for updates.

1. On first launch, click Open System Settings in the macOS prompt. If there was no prompt, open System Settings → Privacy & Security → Accessibility.
2. Turn PinkSwitch on and confirm with your Mac password.
3. If the app is not in the list, click +, choose PinkSwitch in Applications, and turn it on.
4. If macOS asks, quit and reopen PinkSwitch. Then tap the right Option key and check that the layout changes.

### After an update

After a Sparkle update, macOS may ask for Accessibility again. Open System Settings → Privacy & Security → Accessibility and turn PinkSwitch back on. If the switch is already on but Option does nothing, turn it off and on again. If the entry is missing or that does not help, remove PinkSwitch with − and add the app again.

### Updates

Version 2.0.x needs a manual install of 2.1.5. PinkSwitch checks for updates daily by default. Version 2.1.5 respects the saved preference. You can run a manual check from the menu or Settings. Installing an update still asks for confirmation.

This is a test channel. Sparkle signatures protect the feed and the update archive. The ZIP is for Sparkle. For a first install, choose the DMG.

The [PinkSwitch site](https://koskov-space.github.io/PinkSwitch-Releases/) updates automatically from the docs folder on main.
