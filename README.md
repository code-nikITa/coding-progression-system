# Coding Progression System 🎮

![License](https://img.shields.io/github/license/code-nikITa/coding-progression-system)
![Release](https://img.shields.io/github/v/release/code-nikITa/coding-progression-system)
![Python](https://img.shields.io/badge/python-3.9%2B-blue)

Геймифицированный дневник кодинга для Obsidian: один Python-скрипт превращает
данные [WakaTime](https://wakatime.com) в ежедневную заметку с XP, уровнями,
стриками, ачивками, "деревом навыков" по языкам, таблицей лидеров и другими
виджетами. И всё это в виде красиво оформленных карточек прямо в Obsidian 💜

## Скриншоты

<p align="center">
  <img src="assets/todays-session-demo.gif" width="400" alt="Today's Session — карточка дня">
  &nbsp;&nbsp;
  <img src="assets/xp-level-demo.gif" width="400" alt="XP & Level — заполнение уровня">
</p>

<table>
<tr>
<td><img src="assets/streak.png" alt="Streak"></td>
<td><img src="assets/skill-tree.png" alt="Skill Tree"></td>
</tr>
<tr>
<td><img src="assets/weekly-goals.png" alt="Weekly Goals"></td>
<td><img src="assets/todays-achievements.png" alt="Today's Achievements"></td>
</tr>
<tr>
<td><img src="assets/leaderboard.png" alt="Leaderboard"></td>
<td><img src="assets/trophy-room.png" alt="Trophy Room"></td>
</tr>
<tr>
<td><img src="assets/daily-average.png" alt="Daily Average"></td>
<td><img src="assets/xp-14-days.png" alt="XP 14 Days"></td>
</tr>
<tr>
<td><img src="assets/activity-30-days.png" alt="Activity 30 Days"></td>
<td><img src="assets/top-weeks.png" alt="Top Weeks by XP"></td>
</tr>
</table>

## Что нужно

- Python 3.9+ со стандартной библиотекой
- [Obsidian](https://obsidian.md) с установленным плагином **Dataview**
  (виджеты используют `dataviewjs`, поэтому в настройках Dataview должен быть
  включён JavaScript Queries)
- Аккаунт [WakaTime](https://wakatime.com) с установленным плагином-трекером
  для вашего редактора/IDE

## Установка

1. Скачайте [wakatime_to_obsidian.py](https://github.com/code-nikITa/coding-progression-system/releases/latest/download/wakatime_to_obsidian.py) с последнего релиза.
2. Откройте `wakatime_to_obsidian.py` и заполните блок `НАСТРОЙКИ` в начале файла.
   - `WAKATIME_API_KEY` — ваш ключ, страница `https://wakatime.com/settings/api-key`
   - `VAULT_PATH` — абсолютный путь к корневой папке того хранилища, которое открыто в Obsidian
   - `DAILY_FOLDER` — путь от корня vault до папки заметок, например `daily` или `Дневник/Кодинг`
3. Из папки со скриптом запустите команду. На Windows можно использовать `py -3 wakatime_to_obsidian.py`.
   ```sh
   python3 wakatime_to_obsidian.py
   ```
   Скрипт сохранит заметку за сегодня и выведет полный путь к ней.
4. Включите Dataview в **Settings → Community plugins**, затем включите **Enable JavaScript Queries** в настройках Dataview.
   Откройте сохранённую заметку в **Reading view** или **Live Preview**.

Если поля не заполнены или указанный путь не существует, скрипт остановится
с понятным сообщением о том, что нужно исправить — ничего никуда не запишет.

## Если данные не отображаются

### Daily Average падает с ошибкой `reading 'coding_time'`

Обновите `wakatime_to_obsidian.py` и перенесите в него свои значения `VAULT_PATH`,
`DAILY_FOLDER` и `WAKATIME_API_KEY`. Код карточек хранится внутри каждой
созданной заметки, поэтому для исправления уже сохранённой заметки обновите
виджеты командой с её датой.

```sh
python3 wakatime_to_obsidian.py --refresh 2026-12-10
```

`--refresh` берёт время и XP из самой заметки и сохраняет текст под заголовком
**Daily Notes**. При обновлении блоки выше этого заголовка генерируются заново.
Чтобы снова получить статистику за сегодня, запустите скрипт без параметров.

Если на ту же дату в папке уже есть обычная заметка Obsidian, задайте
отдельную папку `DAILY_FOLDER` для дэшборда.

### Терминал показывает время, но часть карточек нулевая

1. Сверьте путь из строки «Заметка сохранена» с расположением файла в
   проводнике Obsidian. `VAULT_PATH` должен указывать на папку, открытую как
   хранилище, а `DAILY_FOLDER` — на папку внутри него. История берётся из
   той же папки, где лежит открытая заметка. [Как открыть папку как vault](https://help.obsidian.md/manage-vaults)
2. Проверьте раздел **WakaTime Data** в режиме исходного текста. Например,
   `coding_time:: 0.01` означает около 36 секунд. В старой версии такое значение
   могло округляться до `0.0h` на карточке. После обновления оно видно в
   **Today's Session** и **Activity (30 Days)**. За столь короткую сессию
   `0 XP` и стрик `0` ожидаемы.
3. После запуска дайте Dataview проиндексировать заметки. Если история ещё
   пуста, переоткройте заметку в **Reading view**. Когда `coding_time:: 0.0`
   записано в самом файле, проверьте статистику за тот же день в WakaTime,
   подключение трекера в редакторе и часовой пояс аккаунта. [Справка WakaTime](https://wakatime.com/faq)

### На macOS появляется `NotOpenSSLWarning` с `LibreSSL 2.8.3`

Это предупреждение старой версии скрипта, где HTTP-запрос выполняли
`requests` и `urllib3`. В обновлённом скрипте запрос выполняет стандартная
библиотека Python. Скачайте обновлённый файл и запустите его тем же `python3`.
[Обсуждение совместимости urllib3 с системным Python на macOS](https://github.com/urllib3/urllib3/issues/3020)

Если скрипт сообщает об ошибке WakaTime API, проверьте ключ при `HTTP 401`
или `403` и повторите запуск позже при сетевом сбое или `HTTP 429`.
При таком сбое уже сохранённая статистика остаётся в файле.

## Автозапуск каждый вечер (необязательно)

Через cron (Linux/macOS):
```
0 23 * * * /usr/bin/python3 /полный/путь/до/wakatime_to_obsidian.py
```
На Windows для той же цели используйте Планировщик заданий.

## Настройка под себя

В начале файла, помимо ключа и пути, есть несколько групп констант,
которые можно менять без риска что-то сломать:

- `XP_PER_HOUR`, `TOP_LANG_BONUS`, `STREAK_BONUS_PER_DAY` — формула начисления XP
- `ACHIEVEMENT_THRESHOLDS` — пороги дневных ачивок (в часах)
- `ACHIEVEMENT_HOUR_BONUS` / `ACHIEVEMENT_STREAK_BONUS` / `ACHIEVEMENT_MILESTONE_BONUS` — бонусы XP за разблокированные ачивки
- `WEEKLY_GOALS` — цели на неделю (часы топ-языка, часы всего, дни подряд)

Все виджеты берут эти значения из Python-констант через f-string, поэтому
цифры в интерфейсе никогда не разойдутся с реальной логикой начисления XP.

## Важно про приватность

`WAKATIME_API_KEY` — секретный ключ, не публикуйте файл с уже заполненным
значением (например, не коммитьте его в открытый git-репозиторий).

## Лицензия

MIT — используйте, меняйте и распространяйте свободно.

---

Нашли баг или есть идея? — [создайте issue](../../issues/new)

---
 
<p align="center">
  <b>Управляешь прогрессом — получаешь удовольствие от процесса</b>
</p>
<p align="center">
  <b>nikITa</b> — контент про IT и разработку<br>
  📱 Telegram: <a href="https://t.me/code_nikITa">@code_nikITa</a> ·
  ▶️ YouTube: <a href="https://www.youtube.com/@nikITa_in_IT">nikITa - путь в IT</a>
</p>
