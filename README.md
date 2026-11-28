# ClipJuice AI - demo

Turn a long stream, a series episode or a film into **one best-of reel** or **vertical Shorts** - on your own Windows PC.
Your videos never leave your computer.

> **This is a demo.** It makes about 10 minutes of finished video with every feature switched on, so you can see what it does.

## What it does

- Finds the funniest, sharpest and most interesting moments (speech, sound and, if you have it, the chat log).
- Cuts only in pauses, never in the middle of a word, and fits the reel to the length you want (1-5 minutes).
- Smart 9:16 framing for phones, and a Shorts mode that makes several ~1-minute clips from one recording.
- Works offline, on any PC (an NVIDIA graphics card makes it faster but is not required).

For your own content, or content you have the right to edit and publish.

## Download and try it

1. Open **[Releases](../../releases/latest)** and download `ClipJuice-AI-Demo-1.0.0-Setup.exe` (about 0.9 GB).
2. Run it. Windows may say *"Windows protected your PC"* because the installer is not code-signed yet:
   click **More info** and then **Run anyway**.
3. Check the download if you like (PowerShell):

   ```powershell
   Get-FileHash .\ClipJuice-AI-Demo-1.0.0-Setup.exe -Algorithm SHA256
   ```

   The result must equal: `a30ffe5c31b771329ee5700a3e5c7d97b0aaa01b849d2abe70f89a40b2911ffa`

Nothing else to install: Python, FFmpeg and the speech model are inside. It needs Windows 10/11 (64-bit) and about 2 GB of free disk space.
Uninstall any time from Windows Settings; your videos and settings are kept unless you ask to delete them.

## Interested?

This is an early demo. If you like it and would want the full version, **write to 6891siv@gmail.com** (or [open an issue](../../issues/new) here)
and I will let you know when it is ready. Tell me what you would want from it - that helps a lot.

## Help

Write to **6891siv@gmail.com**. Start the *Diagnostics* shortcut (Start menu) and attach its short report - it contains no videos.

This repository only hosts downloads; the source code is not published here.

---

# ClipJuice AI - демо

Перетворює довгий стрім, серію чи фільм на **один збірник найкращих моментів** або **вертикальні Shorts** - на вашому комп'ютері з Windows.
Ваші відео ніколи не залишають комп'ютер.

> **Це демо-версія.** Вона робить близько 10 хвилин готового відео з усіма увімкненими можливостями, щоб ви побачили, що програма вміє.

## Що вміє

- Знаходить найсмішніші, найяскравіші й найцікавіші моменти (мова, звук і, якщо є, чат).
- Ріже лише в паузах, ніколи посеред слова, і підганяє ролик під потрібну тривалість (1-5 хвилин).
- Розумне кадрування 9:16 для телефонів і режим Shorts: кілька хвилинних кліпів з одного запису.
- Працює без інтернету на будь-якому ПК (відеокарта NVIDIA прискорює, але не обов'язкова).

Для вашого власного контенту або матеріалу, який ви маєте право редагувати та публікувати.

## Завантажити й спробувати

1. Відкрийте **[Releases](../../releases/latest)** і завантажте `ClipJuice-AI-Demo-1.0.0-Setup.exe` (близько 0,9 ГБ).
2. Запустіть. Windows може показати *«Windows захистила ваш ПК»*, бо інсталятор ще не має цифрового підпису: натисніть **Докладніше**, потім **Все одно виконати**.
3. Контрольна сума SHA-256 (PowerShell: `Get-FileHash .\ClipJuice-AI-Demo-1.0.0-Setup.exe -Algorithm SHA256`): `a30ffe5c31b771329ee5700a3e5c7d97b0aaa01b849d2abe70f89a40b2911ffa`

Нічого більше встановлювати не треба: Python, FFmpeg і модель розпізнавання мови всередині. Потрібні Windows 10/11 (64-біт) і близько 2 ГБ вільного місця.

## Цікаво?

Це рання демо-версія. Якщо вам сподобалось і ви хотіли б повну версію, **напишіть на 6891siv@gmail.com** (або [створіть обговорення](../../issues/new) тут),
і я повідомлю, коли вона буде готова. Розкажіть, що б ви хотіли від програми - це дуже допомагає.

## Допомога

Пишіть на **6891siv@gmail.com**. Ярлик *Diagnostics* у меню «Пуск» створює короткий звіт без відео - додайте його до листа.
