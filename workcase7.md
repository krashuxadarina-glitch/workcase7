МІНІСТЕРСТВО ОСВІТИ І НАУКИ УКРАЇНИ  
КИЇВСЬКИЙ ФАХОВИЙ КОЛЕДЖ ЗВ'ЯЗКУ

ЗВІТ

Про виконання work-case №7  
З дисципліни «Операційні системи»  
На тему: «»

Виконала  
студентка групи БІКС-33  
Руда Дарина Сергіївна

Перевірив викладач  
Сушанова Вікторія Сергіївна

Київ 2026

1\. Планувальники задач: огляд та порівняння

Під час роботи на комп’ютері дуже часто виникає потреба автоматизувати запуск різних процесів. Для цього використовуються **планувальники задач** — спеціальні сервіси або програми, які дозволяють запускати команди або скрипти в заданий час чи через певні проміжки часу.

Основні функції планувальника задач:

1. **Автоматизація запуску процесів** – дозволяє виконувати завдання без ручного втручання.  
2. **Планування повторюваних дій** – щоденні, щотижневі, щомісячні або щорічні задачі.  
3. **Виконання задач при подіях системи** – наприклад, після перезавантаження або при вході користувача.  
4. **Логування результатів** – зберігання інформації про успішне чи невдале виконання завдань.  
5. **Управління пріоритетами та ресурсами** – деякі планувальники дозволяють обмежувати використання CPU або пам’яті для задач.

Порівняння Windows та Linux

| Функція / ОС | Windows | Linux |
| ----- | ----- | ----- |
| Основний планувальник | Task Scheduler | Cron (system cron, user cron) |
| Запуск за часом | Так, точний час, дати, повтори | Так, хвилини, години, дні, місяці, дні тижня |
| Повторюваність | Добові, щотижневі, щомісячні, щорічні | Добові, щотижневі, щомісячні, щорічні, щогодини |
| Події системи | Можна запускати після входу в систему, при логіні користувача | Можна запускати після перезавантаження (@reboot) |
| Інтерфейс | Графічний, через Task Scheduler | Конфігурація через термінал (редагування crontab) |
| Логування | Так, через журнал подій | Так, через лог Cron або системні логи /var/log/cron |

**Скріншот 1:**

<img width="568" height="340" alt="image" src="https://github.com/user-attachments/assets/ee34757b-6f50-4ed9-b1be-e629757a0785" />


<img width="755" height="551" alt="image" src="https://github.com/user-attachments/assets/3ec71c12-403a-40c5-b23b-96dc1074c875" />


<img width="746" height="483" alt="image" src="https://github.com/user-attachments/assets/38be03f8-45ab-41b8-bac4-7c820c309e5a" />


<img width="759" height="524" alt="image" src="https://github.com/user-attachments/assets/ed7001d6-de46-4d46-80c4-fda4fb5eb828" />

 **Опис малюнку:** Графічний інтерфейс Windows Task Scheduler, список запланованих завдань.

2\. Планування задач в Linux за допомогою Cron

**Cron** – це один з найстаріших і найпоширеніших планувальників задач у Linux. Він дозволяє запускати команди або скрипти в заданий час або через певну періодичність. Cron працює як фоновий демон і перевіряє файли crontab кожну хвилину.

Основні принципи роботи Cron:

1. **Файли crontab** – конфігураційні файли, які зберігають список запланованих задач. Кожен користувач може мати власний crontab, також існує системний /etc/crontab.  
2. Синтаксис запису задач:

<img width="597" height="229" alt="image" src="https://github.com/user-attachments/assets/308661a9-062e-4d2a-ac4d-1bcc1ed1f11f" />


3. Спеціальні скорочення для швидкого планування:  
   * @reboot – запуск після перезавантаження  
   * @daily – щодня о 00:00  
   * @hourly – щогодини  
   * @weekly – раз на тиждень  
   * @monthly – раз на місяць  
   * @yearly – раз на рік

Налаштування Cron:

* Переглянути поточні задачі користувача:

```

crontab \-l

```
<img width="762" height="210" alt="image" src="https://github.com/user-attachments/assets/0bc3db01-fdaf-4b9e-b67b-c36e691c6394" />


* Відредагувати crontab користувача (редактор за замовчуванням nano або vi):

```

crontab \-e

```
<img width="748" height="84" alt="image" src="https://github.com/user-attachments/assets/92fbee12-395b-4ea4-8fe0-6dcf8ba25472" />


* Видалити всі задачі користувача:
```

crontab \-r

```
<img width="760" height="61" alt="image" src="https://github.com/user-attachments/assets/209fe8e4-e84e-42f7-b8af-df1fbe8aeac9" />


* Після редагування Cron автоматично застосовує зміни, перезавантаження демону не потрібне.

**Логи Cron:**
<img width="660" height="132" alt="image" src="https://github.com/user-attachments/assets/746d5037-d174-4057-ab70-aefcfe666bcd" />


<img width="762" height="507" alt="image" src="https://github.com/user-attachments/assets/9bf8da9c-7592-47dd-a6e4-ec656c1b5e79" />

<img width="763" height="340" alt="image" src="https://github.com/user-attachments/assets/a143f4d9-72ff-4ff8-b582-9bdd236aeade" />

<img width="756" height="482" alt="image" src="https://github.com/user-attachments/assets/078a7cc3-58e5-4637-9144-366e9949bc8f" />

<img width="742" height="193" alt="image" src="https://github.com/user-attachments/assets/5f843c60-dc27-4839-a0fb-b0eabdcef216" />

* 

| Команда | Навіщо виконувалася (Мета) |
| :---- | :---- |
| sudo cat /var/log/cron | Для перегляду системного логу планувальника. Оскільки файл захищений, використовувався sudo. Це дозволило побачити історію редагування задач. |
| crontab \-e | Для відкриття текстового редактора (nano) та створення розкладу автоматичних завдань для поточного користувача. |
| sudo systemctl status crond | Для перевірки стану фонового демона. Саме ця команда допомогла виявити, що планувальник був вимкнений (inactive). |
| sudo systemctl start crond | Для запуску служби планувальника, щоб додані в crontab завдання почали виконуватися. |
| sudo systemctl enable crond | Для налаштування автозапуску служби після кожного завантаження операційної системи. |
| sudo journalctl \-u crond | Для перегляду повідомлень про роботу сервісу через системний менеджер журналів systemd. |
| cat \~/test\_cron/it\_works.txt | Для фінальної перевірки: якщо файл містить записи дати й часу, це підтверджує успішне виконання завдання за розкладом. |

Альтернативи Cron:

1. **systemd timers** – сучасна заміна Cron, інтегрується з systemd, підтримує більш точне планування та управління службами. Можна запускати завдання одноразово, періодично, після зависимостей.  
2. **at** – для одноразового запуску команд у заданий час, не підтримує повторювані задачі.  
3. **fcron** – суміш Cron та at, підтримує додаткові умови, наприклад запуск тільки якщо комп’ютер увімкнений або є підключення до мережі.  
4. **anacron** – використовується для завдань, які можуть бути пропущені, якщо комп’ютер був вимкнений, тобто дозволяє виконати задачі після того, як машина знову запрацювала.

**Скріншот 2:** Вставити термінал з командою crontab \-e і прикладом кількох задач.  
 **Опис малюнку:** Редагування користувацького crontab у Linux з різними періодами запуску та коментарями.



3\. Приклади планування задач
```
3.1 Виконання задачі о визначеному часі

\# Запуск скрипту backup.sh щодня о 8:00

0 8 \* \* \* /home/user/backup.sh
```
* Пояснення: перша цифра – хвилина (0), друга – година (8), решта – всі дні, місяці та дні тижня.

3.2 Виконання задачі двічі на день
```
\# Запуск скрипту cleanup.sh о 9:00 та 21:00

0 9,21 \* \* \* /home/user/cleanup.sh
```
* Пояснення: 9,21 означає дві години запуску.

3.3 Виконання тільки у будні
```
\# Видалення тимчасових файлів з 8:00 до 18:00 у будні (понеділок-п’ятниця)

0 8-18 \* \* 1-5 /home/user/remove\_temp.sh
```
* Пояснення: 8-18 – години з 8 до 18, 1-5 – дні тижня (понеділок-п’ятниця).

<img width="756" height="544" alt="image" src="https://github.com/user-attachments/assets/d536fe16-f75a-4cf8-b17d-9404d60ae3fd" />


3.4 Виконання задач у різні періоди
```
\# Раз на рік

0 0 1 1 \* /home/user/yearly\_report.sh

\# Раз на місяць

0 0 1 \* \* /home/user/monthly\_report.sh

\# Щодня

0 7 \* \* \* /home/user/daily\_task.sh

\# Щогодини

0 \* \* \* \* /home/user/hourly\_check.sh

\# Після перезавантаження

@reboot /home/user/startup\_task.sh
```
**Скріншот 3:
<img width="628" height="410" alt="image" src="https://github.com/user-attachments/assets/22d9b516-a7a5-4595-a882-84ca66cb4d98" />

**Опис малюнку:** Повний список активних cron-завдань користувача з різними періодами запуску.

<img width="752" height="550" alt="image" src="https://github.com/user-attachments/assets/e17b4008-5eaf-4982-8979-ed2cf5544805" />

    Я прописала кілька скриптів для автоматизації процесів у папці \~/test\_cron, зокрема щоденний бекап о 8:00, очищення системи двічі на добу та виконання робочих завдань у будні дні. Також я додала розклад для формування звітів і запуск окремого скрипту під час кожного завантаження системи, а зараз якраз завершую редагування та зберігаю всі внесені зміни у файл.  
4\. Використання альтернативи Cron – systemd timers

Я обрала **systemd timers**, оскільки вони дозволяють не лише повторювані задачі, а й точне управління запуском служб, підтримку умов та журналювання через systemd.

Налаштування systemd timer

1. Створюємо сервіс (backup.service):

<img width="755" height="560" alt="image" src="https://github.com/user-attachments/assets/4ed8f870-673c-49aa-850b-2feb7ea79392" />

```
\[Unit\]

Description=Backup service

\[Service\]

Type=oneshot

ExecStart=/home/user/backup.sh
```

2. Створюємо таймер (backup.timer):

<img width="750" height="544" alt="image" src="https://github.com/user-attachments/assets/d244dbb3-87fc-4c0b-a3a2-d6413f3b2fdb" />
```

\[Unit\]

Description=Run backup daily at 08:00

\[Timer\]

OnCalendar=\*-\*-\* 08:00:00

Persistent=true

\[Install\]

WantedBy=timers.target
```
* Persistent=true – виконує завдання навіть якщо комп’ютер був вимкнений у заданий час.  
3. Активуємо таймер:  
 


```

sudo systemctl enable \--now backup.timer
```

4. Перевіряємо статус всіх таймерів:

```

systemctl list-timers

```

**Скріншот 4:** 

<img width="720" height="408" alt="image" src="https://github.com/user-attachments/assets/18254a2c-cddd-479d-b772-6be5c6e0ed07" />
<img width="754" height="502" alt="image" src="https://github.com/user-attachments/assets/ff38ef00-b090-4c87-99f2-a952bb04e84f" />


 **Опис малюнку:** Таймер systemd, який виконує резервне копіювання щодня о 8:00 з можливістю відстеження виконання.

Висновок

Планувальники задач – ключовий інструмент для автоматизації рутинних процесів у будь-якій ОС. Вони дозволяють економити час, зменшувати людський фактор та забезпечують стабільність виконання завдань.

* **Linux** пропонує дуже гнучкі можливості: стандартний Cron для періодичних задач, systemd timers для інтеграції зі службами, anacron для завдань, що пропущені під час вимкнення.  
* **Windows** має графічний Task Scheduler, простий для новачків, але менш гнучкий у складних сценаріях автоматизації.

Використання альтернатив Cron, як-от **systemd timers**, дозволяє робити точне планування, зберігати лог виконання через systemd та враховувати стан системи при запуску задач. Це особливо важливо для серверів, робочих станцій та автоматизації критично важливих процесів.
<img width="752" height="350" alt="image" src="https://github.com/user-attachments/assets/0d9da44b-3b13-46a9-b573-89e6c34813f6" />

 **Опис малюнку:** Порівняння двох планувальників задач: класичний Cron та сучасний systemd timer.

| English Term | Translation (Ukrainian) | Context / Definition |
| :---- | :---- | :---- |
| **Task Scheduler** | Планувальник завдань | A tool that automates the execution of programs. |
| **Unit file** | Юніт-файл | A configuration file used by systemd. |
| **OnCalendar** | За календарем | A directive that defines when a timer should trigger. |
| **Persistent** | Постійний / Стійкий | Ensures the task runs if the scheduled time was missed. |
| **One-shot service** | Одноразовий сервіс | A service that runs a task and then exits. |
| **To enable** | Активувати / Увімкнути | To set a service to start automatically. |
| **To trigger** | Спрацювати / Запустити | The action of starting a task by a timer. |
| **Command not found** | Команду не знайдено | An error when the shell doesn't recognize a command. |
| **Backup** | Резервне копіювання | Creating a copy of data to protect against loss. |
| **Reliability** | Надійність | The ability of a system to perform consistently. |

Conclusion

In this laboratory work, I have explored various methods of task automation within the Linux operating system, specifically focusing on **Cron** and **systemd timers**.

The practical implementation demonstrated that while **Cron** remains a simple and effective tool for periodic tasks, **systemd timers** offer a more robust and modern alternative. Key advantages of systemd timers include precise logging through the system journal, the ability to handle missed tasks after system downtime (via the Persistent property), and clear visibility of the next scheduled execution time.

Through the configuration of the backup.service and backup.timer units, I have successfully automated a backup process, ensuring it runs reliably at a scheduled time. This experience highlights the importance of choosing the right automation tool based on the complexity and criticality of the task at hand.
