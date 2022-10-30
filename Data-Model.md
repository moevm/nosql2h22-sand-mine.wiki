# Sand Mine. Модель данных
# Нереляционная модель данных (Neo4j)

## Графическое представление

![Графическое представление нереляционной модели данных](https://sun9-west.userapi.com/sun9-55/s/v1/ig2/DwPt_YVDUbDND8hfYZwAtxbwuVbr1NrikOG5UoTauKZCUVbSVx7Tk0888cHYFhfNKFlKk38JUktbvG2IbH2Uv6Mw.jpg?size=411x629&quality=96&type=album)

## Описание назначений коллекций, типов данных и сущностей

- Узел Worker - представляет сущность работника карьера
- Узел Shift - представляет сущность смены
- Узел Zone - представляет сущность зоны (карьера)
- Узел Mine Stats - представляет сущность статистики добычи у конкретной зоны

## Оценка удельного объема информации, хранимой в модели (сколько потребуется памяти, чтобы сохранить объекты, как объем зависит от количества объектов)

### Узел Worker

Данный узел имеет следующие атрибуты:

- _id - ${V_{id}}$ 4 байта
- surname - string - ${V_{surname}} = 2b * N_s$, где $N_{surname}$ будет 50. Тогда ${V_{surname} = 100}$
- name - string - ${V_{name} = 2b * N_{name}}$, где ${N_{name}}$ будет 50. Тогда ${V_{name} = 100b}$
- patronymic - string - ${V_{patronymic} = 2b * N_{patronymic}}$, где ${N_{patronymic}}$ будет 50. Тогда ${V_{patronymic} = 100b}$
- email - string - ${V_{email}} = 2b * N_{email}$, где ${N_{email}}$ будет 50. Тогда ${V_{email} = 100b}$
- phone_number - string - ${V_{phone\_number} = 15b}$
- passport - string - ${V_{passport} = 2b * N_{passport}}$, где ${N_{passport}}$ будет 50. Тогда ${V_{passport} = 100b}$
- role - string - $V_{role} = 2b * N_{role}$, где $N_{role}$ будет 64. Тогда $V_{role} = 128b$
- pass_id - $V_{pass\_id}$ = 4b
- password - string - ${V_{password} = 128b}$

Также у узла есть связь(и):
- HAS_ACCESS_TO с узлом Zone

${V_{has\_access\_to} = 4b}$,

- HAS_SHIFT с узлами смен (максимум на 30 дней назад и вперед от текущей даты)
  
${V_{has\_shift} = 60 * 4b = 240b}$

Суммарный объем памяти, занимаемый одним узлом Worker: 

${V_{worker} = V_{id} + V_{surname} + V_{name} + V_{patronymic} + V_{email} + V_{phone\_number} + V_{passport} + V_{role} + V_{pass\_id} + V_{password} + V_{has\_access\_to} + V_{has\_shift} = 1038b}$

### Узел Shift

Данный узел имеет следующие атрибуты:

- _id - ${V_{id}}$ 4 байта
- date - DateTime - ${V_{date}}$ 8 байт
- attended - Boolean - ${V_{attended}}$ 1 бит

Также у узла есть связь(и):
- IN c зоной, в которой проходит текущая смена.

${V_{in} = 4b}$,

Суммарный объем памяти, занимаемый одним узлом Shift:

${V_{shift} = V_{id} + V_{date} + V_{attended} + V_{in} = 12b\ 1 bit}$

### Узел Zone

Данный узел имеет следующие атрибуты:

- _id - ${V_{id}}$ 4 байта
- name - string - ${V_{name} = 2b * N_{name}}$, где ${N_{name}}$ будет 50. Тогда ${V_{name} = 100b}$

Также у узла есть связь(и):
- HAS_STATS с узлом Mine Stats (максимум хранится статистика за последние 365 дней)

${V_{has\_stats} = 365 * 4b = 1460b}$,

Суммарный объем памяти, занимаемый одним узлом Mine Stats: 

${V_{zone} = V_{id} + V_{name} + V_{has\_stats} = 1564b}$

### Узел Mine Stats

Данный узел имеет следующие атрибуты:

- _id - ${V_{id}}$ 4 байта
- date - Date - ${V_{date} = 3b}$
- weight - float - ${V_{weight} = 4b}$
- last_edit_time - DateTime - ${V_{last\_edit\_time}} = 8b$

Также у узла есть связь(и):
- LAST_EDITED c узлом Worker, который последний редактировал данный узел.
$V_{last\_edited} = 4b$

Суммарный объем памяти, занимаемый одним узлом Mine Stats: 

${V_{mine\_stats} = V_{id} + V_{date} + V_{weight} + V_{last\_edit\_time} + V_{last\_edited} = 23b}$

## Избыточность модели (отношение между фактическим объемом модели и “чистым” объемом данных).

Пусть:
- W - число работников;
- Z - число зон(128 - берем по максимуму);
- $V^W_i$ - объем данных, занимаемый полем i узла Worker;
- $V^S_i$ - объем данных, занимаемый полем i узла Shift;
- $V^Z_i$ - объем данных, занимаемый полем i узла Zone;
- $V^M_i$ - объем данных, занимаемый полем i узла Mine Stats;
- Количество доступов у каждого работника берем по максимуму;

**"Чистый" объем данных**:

$V_{чист} = W * ((V^W_{id} + V^W_{name} + V^W_{surname} + V^W_{patronymic} + V^W_{email} + V^W_{phone\_number} + V^W_{passport} + V_{pass\_id} + V^W_{password} + V^W_{role} + 128 * V^Z_{id}) + 60 * (V^S_{date} + V^S_{attended} + V^Z_{id})) + Z * ((V^Z_{name} + V^Z_{id}) + 365 * (V^M_{date} + V^M_{weight} + V^M_{last_edit_time} + V^W_{id})) = W * ((4 + 100 + 100 + 100 + 100 + 15 + 100 + + 4 + 128 + 128 + 128 * 4) + 60 * (8 + 1/8 + 4)) + 128 * ((100 + 4) + 365 * (3 + 4 + 8 + 4)) = W * 2018 + 900992b$

При W = 100, количество данных, занимаемой "чистыми" данными = 100 * 2018 + 900992b = 2918992

**Фактический объем данных для модели Neo4j**:

$V_{факт} = W * ((V^W_{id} + V^W_{name} + V^W_{surname} + V^W_{patronymic} + V^W_{email} + V^W_{phone\_number} + V^W_{passport} + V_{pass\_id} + V^W_{password} + V^W_{role} + Z * V_{has\_access\_to} + 60 * V_{has\_shift}) + 60 * (V_{id} + V_{date} + V_{attended} + V_{in})) + Z * ((V^Z_{id} + V^Z_{name} + 365 * V^Z_{has\_stats}) + 365 * (V^M_{id} + V^M_{date} + V^M_{weight} + V_{last\_edit\_time} + V_{last\_edited})) = W * ((4 + 100 + 100 + 100 + 100 + 15 + 100 + 4 + 128 + 128 + 128 * 4 + 60 * 4) + 60 * (4 + 8 + 1/8 + 4)) + 128 * ((4 + 100 + 365 * 4) + 365 * (4 + 3 + 4 + 8 + 4)) = W * 2498 + 1274752b$ 

При W = 100, количество данных, занимаемой Neo4j моделью = 100 * 2498 + 1274752 = 3772752

$\frac{V_{факт}}{V_{чист}} = 1.29$

## Направление роста модели при увеличении количества объектов каждой сущности.

## Запросы к модели, с помощью которых реализуются сценарии использования

1. Добавление работника

```
create(
    worker: WORKER {
        name: "ivan",
        surname: "ivanov",
        pass_id: "12312312"
        role: "worker",
        patronymic: "ivanovich",
        email: "ivanov@mail.ru",
        phone_number: "89123456789",
        passport: "0000000000",
        password: "password"
    }
)
```

2. Редактирование информации о работнике

```
match(
    worker: WORKER {
        email: "ivanov@gmail.com"
    }
)
set worker.surname = "kuzubov",
    worker.name = "mihail"
```

3. Добавление смены работника

```
match(
    worker: WORKER {
        email:"ivan1@mail.com"
    }
) 
create(
    worker
)-[:HAS_SHIFT]->(
    shift: SHIFT {
        date: date("2022-06-01"), attended: TRUE
    }
)
```
4. Получение смен работника

```
match (
    worker: WORKER {
        email: "ivanov@gmail.com"
    }
)-[:HAS_SHIFT]->(
    shift: SHIFT
) return shift
```

5. Получение смен работника за период

```
match(
    worker: WORKER {
        email: "ivanov@gmail.com"
    }
)-[:HAS_SHIFT]->(
    shift: SHIFT
)
where shift.date > date("2022-01-01") and
      shift.date < date("2023-01-01")
return shift
```

6. Получение всех смен

```
match(
    shift: SHIFT
) return shift
```

7. Добавление зоны к смене

```
match(
    worker: WORKER {
        email: "ivanov@mail.ru2"
    }
)-[:HAS_SHIFT]->(
    shift: SHIFT
), (
    zone: ZONE {
        name: "ZONE1"
    }
)
create(
    shift
)-[:IN]->(
    zone
)
```

8. Получение работника по email

```
match(
    n: WORKER
)
where n.email = "ivanov@mail.ru"
return n
```

9. Получение всех работников
    
```
match(
    worker: WORKER
)
return worker
```

10. Получение всех администраторов и охранников
    
```
match(
    worker: WORKER
)
where worker.role = "admin" or
      worker.role = "warden"
return worker
```

11. Удаление работника из базы данных по email

```
match(
    worker: WORKER {
        email: "ivanov@mail.ru"
    }
)-[r1:HAS_SHIFT]->(
    shift: SHIFT
)-[r2]->(n) 
delete r1, shift

match(
    worker: WORKER {
        email: "ivanov@mail.ru"
    }
)-[r1:HAS_ACCESS_TO]->(
    zone: ZONE
)
delete r1, worker
```

Сначала удаляется связь работника со сменой, смена. Потом удаляется связь работника с зоной и сам работник.

12. Добавление доступа работника в зону

```
match(
    worker: WORKER {
        email: "alex3@mail.ru"
    }
), (zone: ZONE {
    name: "ZONE1"
    }
) 
create(
    worker
)-[r1:HAS_ACCESS_TO]->(
    zone
)
```

13. Удаление доступа работника в зону

```
match(
    worker: WORKER {
        email: "alex3@mail.ru"
    }
)-[r1:HAS_ACCESS_TO]->(
    zone: ZONE {
        name: "ZONE1"
    }
)
delete r1
```

14. Добавление зоны

```
create(
    zone: ZONE {
        name: "ZONE1"
    }
)
```

15. Удаление зоны

```
match(
    worker: WORKER
)-[r1:HAS_ACCESS_TO]->(
    zone: ZONE {
        name: "ZONE1"
    }
)-[r2:HAS_STATS]->(
    mine_stats: MINE_STATS
)
delete r1, r2, mine_stats, zone
```

При удалении зоны, удаляются связи и статистика

16. Добавление статистики добычи

```
match(
    worker: WORKER {
        email: "ivan1@mail.com"
    }
)
create(
    mine_stats: MINE_STATS {
        date: date("2022-01-01"),
        last_edit_time: datetime("2022-01-01T11:00:00"),
        weight: 1.234
    }
)<-[:LAST_EDITED]-(
    worker
)
```

17. Добавление статистики добычи к зоне

```
match(
    zone: ZONE {
        name: "ZONE1"
    }
), (
    worker: WORKER {
        email: "ivan1@mail.com"
    }
)
create(
    worker
)-[:LAST_EDITED]->(
    mine_stats: MINE_STATS {
        date: date("2022-01-01"),
        last_edit_time: datetime("2022-01-01T11:00:00"),
        weight: 1.234
    }
), (
    zone
)-[:HAS_STATS]->(
    mine_stats
)
```

18. Редактирование статистики о добыче в зоне

```
match(
    zone: ZONE {
        name: "ZONE1"
    }
)-[has_stats:HAS_STATS]->(
    mine_stats: MINE_STATS
)-[last_edited:LAST_EDITED]->(
    worker: WORKER
)
set mine_stats.last_edit_time = datetime("2022-11-11T11:10:11"),
    mine_stats.weight = 3.123
delete last_edited
create(
    worker
)-[:LAST_EDITED]->(
    mine_stats
)
```

19. Получение всей статистики о добыче

```
match(
    mine_stats: MINE_STATS
)
return mine_stats
```

20. Получение статистики о добыче в определенной зоне

```
match(
    zone: ZONE {
        name: "ZONE1"
    }
)-[:HAS_STATS]->(
    mine_stats
)
return mine_stats
```

21. Получение статистики о добыче за определенный период в зоне

```
match(
    zone: ZONE {
        name: "ZONE1"
    }
)-[:HAS_STATS]->(
    mine_stats
) 
where mine_stats.date > date("2022-11-10") and
      mine_stats.date < date("2023-01-01")
return mine_stats
```

22. Получение работника по пропуску

```
match(
    worker: WORKER {
        pass_id: "12312312"
    }
)
return worker 
```

23. Получение зоны на который проходит смена работника

```
match(
    worker: WORKER {
        mail: "ivanov@mail.ru"
    }
)-[r1:HAS_SHIFT]->(
    shift: SHIFT {
        date: date("2022-10-01")
    }
)-[r2:IN]->(
    zone: ZONE
)
return zone
```

24. Получить зоны, в которые есть пропуск у работника

```
match(
    worker: WORKER {
        pass_id: "12312312"
    }
)-[:HAS_ACCESS_TO]->(
    zone: ZONE
)
return zone
```

# Реляционная модель данных (SQL)

## Графическое представление

![Графическое представление реляционной модели данных](https://sun9-north.userapi.com/sun9-87/s/v1/ig2/l1ymTY6G0Et7uM8l1mQaPVkV_1cnsexq6wGEdTOjpmFBT15K3QDGxzyoBmBHAd7G2p-hFUGeLsEuOFqkrYwcBPru.jpg?size=918x841&quality=96&type=album)

## Описание назначений коллекций, типов данных и сущностей

- Таблица Worker - таблица работников
- Таблица Pass_to_Zone - таблица, содержащая id пропуска и id зоны, в которую он ведет
- Таблица Shift - таблица смен работника
- Таблица Zone - таблица зон
- Таблица Mine_Stats - таблица со статистикой о добыче в каждой зоне

## Оценка удельного объема информации, хранимой в модели (сколько потребуется памяти, чтобы сохранить объекты, как объем зависит от количества объектов)

### Таблица Worker

Данная таблица имеет следующие поля:

- worker_id - UNSIGNED INT - $V_{worker\_id}$ = 4b
- email - VARCHAR(100) - ${V_{email} = 100b}$
- surname - VARCHAR(100) - ${V_{surname} = 100b}$
- name - VARCHAR(100) - ${V_{name} = 100b}$
- patronymic - VARCHAR(100) - ${V_{patronymic} = 100b}$
- passport - VARCHAR(100) - ${V_{passport} = 100b}$
- phone_number - CHAR(15) - ${V_{phone\_number} = 15b}$
- password - VARCHAR(128) - ${V_{password} = 128b}$
- role - VARCHAR(128) - $V_{role} = 128b$
- pass_id - UNSIGNED INT - $V_{pass\_id}$ = 4b

Суммарный объем памяти, занимаемый одной строкой в таблице Worker:

${V_{worker} = V_{worker\_id}  + V_{email} + V_{surname} + V_{name} + V_{patronymic} + V_{passport} + V_{phone\_number} + V_{password} + V_{role} + V_{pass\_id} = 779b}$

### Таблица Pass_to_Zone

Данная таблица имеет следующие поля:

- pass_id - UNSIGNED INT- ${V_{pass\_id} = 4b}$
- zone_id - UNSIGNED INT- ${V_{zone\_id} = 4b}$

Ограничения на количество зон такие же. Тогда суммарный объем памяти, занимаемый одним пропуском в таблице Pass_to_Zone:

${V_{pass\_to\_zone} = 128 * (V_{pass\_id} +  V_{zone\_id})  = 1024b}$

### Таблица Shift

Данная таблица имеет следующие поля:

- worker_id - VARCHAR(100) - ${V_{worker\_id} = 4b}$
- shift_id - UNSIGNED INT- ${V_{shift\_id} = 4b}$
- zone_id - UNSIGNED INT- ${V_{zone\_id} = 4b}$
- date - DATETIME - ${V_{date} = 8b}$
- attended - BIT - ${V_{attended} = 1 bit}$

Ограничения на количество смен работника такие же. Тогда суммарный объем памяти, занимаемый одним работником в таблице Shift:

${V_{shift} = 60 * (V_{worker\_id} + V_{shift\_id} + V_{zone\_id} + V_{date} + V_{attended}) = 1208b}$

### Узел Zone

Данная таблица имеет следующие поля:

- zone_id - UNSIGNED INT- ${V_{zone\_id} = 4b}$
- name - VARCHAR(100) - ${V_{name} = 100b}$

Ограничения на количество зон такие же. Тогда суммарный объем памяти, занимаемый одной строкой в таблице Pass_to_Zone:

${V_{zone} = V_{zone\_id} + V_{name} = 104b}$

### Узел Mine_Stats

Данная таблица имеет следующие поля:

- zone_id - UNSIGNED INT- ${V_{zone\_id} = 4b}$
- date - DATE - ${V_{date} = 3b}$
- weight - DECIMAL(32, 8) - ${V_{weight} = 4b}$
- last_editor_id - UNSIGNED INT - ${V_{last\_editor\_id} = 4b}$
- last_edit_time - DATETIME - ${V_{last\_edit\_time} = 8b}$

Ограничения на количество статистик добычи такие же. Тогда суммарный объем памяти, занимаемый одной зоной в таблице Mine_Stats:

${V_{mine\_stats} = 365 * (V_{zone\_id} + V_{date} + V_{weight} + V_{last\_editor\_id} + V_{last\_editor\_time}) =  8395b}$

## Избыточность модели (отношение между фактическим объемом модели и “чистым” объемом данных).

Пусть:
- W - число работников;
- Z - число зон(128 - берем по максимуму);
- $V^W_i$ - объем данных, занимаемый полем i таблицы Worker;
- $V^S_i$ - объем данных, занимаемый полем i таблицы Shift;
- $V^Z_i$ - объем данных, занимаемый полем i таблицы Zone;
- $V^M_i$ - объем данных, занимаемый полем i таблицы Mine Stats;
- $V^{PZ}_i$ - объем данных, занимаемый полем i таблицы Pass to Zone;
- Количество доступов у каждого работника берем по максимуму;

**"Чистый" объем данных.**

Чистый объем данных посчитали ранее. 
$V_{чист} = W * 1598 + 900992b

При W = 100, количество данных, занимаемой "чистыми" данными = 100 * 2018 + 900992b = 2918992

**Фактический объем данных для модели SQL**:

$V_{факт} = W * ((V^W_{worker_id} + V^W_{email} + V^W_{surname} + V^W_{name} + V^W_{patronymic} + V^W_{phone\_number} + V^W_{passport} + V^W_{pass\_id} + V^W_{password} + V^W_{role}) + 60 * (V^S_{worker_id} + V^S_{shift_id} + V^S_{zone_id} + V^S_{date} + V^S_{attended}) + Z * (V^{PZ}_{pass\_id} + V^{PZ}_{zone\_id})) + Z * ((V^Z_{zone_id} + V^Z_{name}) + 365 * (V^M_{zone_id} + V^M_{date} + V^M_{weight} + V^M_{last\_editor\_id} + V^M_{last\_edit\_time})) = W * ((4 + 100 + 100 + 100 + 100 + 15 + 100 + 4 + 128 + 128) + 60 * (4 + 4 + 4 + 8 + 1/8) + 128 * (4 + 4)) + 128 * ((4 + 100) + 365 * (4 + 3 + 4 + 4 + 8)) = W * 3010b + Z * 1274752b$ 

При W = 100, количество данных, занимаемой SQL моделью = 100 * 3010 + 1274752 = 4284752

$\frac{V_{факт}}{V_{чист}} = 1.46$

## Запросы к модели, с помощью которых реализуются сценарии использования

1. Создание таблицы WORKER

```
CREATE TABLE WORKER (
    worker_id INTEGER PRIMARY KEY AUTOINCREMENT,
    email VARCHAR(100) NOT NULL UNIQUE,
    name VARCHAR(100) NOT NULL,
    surname VARCHAR(100) NOT NULL,
    surname VARCHAR(100) NOT NULL,
   	patronymic VARCHAR(100),
    passport VARCHAR(100) NOT NULL UNIQUE,
    phone_number CHAR(15) UNIQUE,
    password VARCHAR(64) NOT NULL,
    role VARCHAR(64) NOT NULL,
    pass_id UNSIGNED INT NOT NULL UNIQUE,
    FOREIGN KEY (pass_id) REFERENCES PASS_TO_ZONE (pass_id)
);
```

2. Создание таблицы ZONE

```
CREATE TABLE ZONE (
	zone_id INTEGER PRIMARY KEY AUTOINCREMENT,
    name VARCHAR(100)
);
```

3. Создание таблицы PASS_TO_ZONE

```
CREATE TABLE PASS_TO_ZONE (
 	pass_id INTEGER,
    zone_id INTEGER,
  	PRIMARY KEY (pass_id, zone_id),
    FOREIGN KEY (zone_id) REFERENCES zone(zone_id)
);
```

4. Создание таблицы Shift

```
CREATE TABLE Shift (
    worker_id INTEGER,
    shift_id INTEGER PRIMARY KEY AUTOINCREMENT,
	zone_id UNSIGNED INT NOT NULL,
    date DATETIME NOT NULL,
  	attended BIT,
    FOREIGN key (worker_id) REFERENCES worker (worker_id)
);
```

5. Создание таблицы Mine_Stats

```
CREATE TABLE MINE_STATS (
    zone_id UNSIGNED INT,
    date DATE,
    weight DECIMAL(32,8) NOT NULL,
    last_editor_id UNSIGNED INT NOT NULL,
    last_edit_time DATETIME NOT NULL,
    FOREIGN KEY (zone_id) REFERENCES ZONE (zone_id),
    FOREIGN KEY (last_editor_id) REFERENCES WORKER (worker_id),
    PRIMARY KEY (zone_id,date)
);
```

6. Добавление работника

```
INSERT INTO WORKER (
    email, 
    name,
    patronymic,
    passport,
    phone_number,
    password,
    role,
    pass_id,
    surname
) VALUES (
  'ivanov@mail.ru',
  'ivan',
  'ivanovich',
  '000000000',
  '89141395555',
  'password',
  'worker',
  '123123123',
  'ivanov'
);
```

7. Редактирование информации о работнике

```
UPDATE WORKER
SET role = 'admin',
    name = 'piter'
WHERE email = 'ivanov1@mail.ru'
```

8. Получение работника по email

```
SELECT * FROM WORKER where email = 'ivanov@mail.ru'
```
9. Добавление смены работника

```
INSERT INTO SHIFT (
    worker_id,
    zone_id,
    date,
    attended
) VALUES (
  1,
  1,
  "2022-01-01",
  TRUE
);
```

10. Получение смен работника

```
SELECT SHIFT.date, SHIFT.attended FROM WORKER
INNER JOIN SHIFT ON WORKER.worker_id == SHIFT.worker_id WHERE WORKER.worker_id == 1
```

11. Получение смен работника за период

```
SELECT SHIFT.date, SHIFT.attended FROM WORKER
INNER JOIN SHIFT ON WORKER.worker_id == SHIFT.worker_id WHERE WORKER.worker_id ==1 AND
           SHIFT.date BETWEEN DATETIME("2021-01-02") AND
                              DATETIME("2022-02-02")
```

12.  Получение всех смен

```
SELECT * FROM SHIFT
```

13. Добавление зоны к смене у работника

```
UPDATE SHIFT
SET zone_id = 2 
WHERE SHIFT.shift_id in (
    SELECT shift_id FROM SHIFT
    INNER JOIN WORKER ON (SHIFT.worker_id==WORKER.worker_id)
    WHERE WORKER.worker_id == 1 AND
          SHIFT.date="2022-01-02"
)
```

14. Получение всех работников

```
SELECT * FROM WORKER
```

15.  Получение всех администраторов и охранников
    
```
SELECT * FROM WORKER 
WHERE WORKER.role == 'admin' OR
      WORKER.role == 'warden'
```

16. Удаление работника из базы данных по email

```
DELETE FROM WORKER
WHERE WORKER.email == 'ivanov@mail.ru'
```

17.  Добавление зоны

```
INSERT INTO ZONE(
    name
) VALUES (
    "zone3"
)
```

18. Удаление зоны

```
DELETE FROM ZONE
WHERE ZONE.name == "zone3"
```

19.  Добавление статистики добычи

```
INSERT INTO MINE_STATS (
    zone_id,
    date,
    weight,
    last_editor_id,
    last_edit_time
) VALUES(
    1,
    DATE("2022-01-01"),
    32.11,
    1,
    DATETIME("2022-01-01 11:00:00")
)
```

20. Редактирование статистики о добыче в зоне

```
UPDATE MINE_STATS
SET weight = 11.11,
    last_editor_id = 1,
    last_edit_time = "2022-03-03 11:00:12"
WHERE zone_id IN (
    SELECT zone_id FROM ZONE
    WHERE ZONE.name == "zone1"
)
```

21.  Получение всей статистики о добыче

```
SELECT * FROM MINE_STATS
```

22. Получение статистики о добыче за определенный период в зоне

```
SELECT * FROM MINE_STATS
WHERE MINE_STATS.date < "2023-01-01" AND
      MINE_STATS.date > "2022-01-01" AND
      MINE_STATS.zone_id == 1
```

23.  Получение работника по пропуску

```
SELECT * FROM WORKER
WHERE WORKER.pass_id == 123123123
```

24. Получение зоны на который проходит смена работника

```
SELECT ZONE.zone_id, ZONE.name FROM WORKER
INNER JOIN SHIFT ON WORKER.worker_id == SHIFT.worker_id
INNER JOIN ZONE ON SHIFT.zone_id == ZONE.zone_id
WHERE WORKER.worker_id == 1
```

25. Добавление зоны к пропуску работника

```
INSERT INTO PASS_TO_ZONE (
    pass_id,
    zone_id
) VALUES (
  '123123123',
  '1'
)
```

26. Получение зоны, в которые есть пропуск у работника

```
SELECT ZONE.zone_id, ZONE.name FROM WORKER 
INNER JOIN PASS_TO_ZONE ON WORKER.pass_id == PASS_TO_ZONE.pass_id
INNER JOIN ZONE ON PASS_TO_ZONE.zone_id == ZONE.zone_id 
WHERE WORKER.pass_id == 123123123
```

# Сравнение SQL и NoSQL
- Отношение фактических данных к "чистым" дали следующие результаты: для SQL - 1.46, для NoSQL - 1.29. Таким образом, получили, что NoSQL модель более экономична по памяти, нежели SQL.
- Neo4j имеет преимущество в виде графовой структуры. Данная структура позволяет избежать создание дополнительных таблиц для связей путем создания связей между узлами данных.
- Количество запросов, необходимых для выполнения сценариев использования в SQL модели больше.

Вывод: для данной задачи определенно лучше использовать NoSQL модель. Она занимает меньше места, и с ней проще работать.
