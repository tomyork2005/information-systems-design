<div align="center">

Университет ИТМО

Дисциплина «Проектирование информационных систем»

**Практическая работа № 4**

**ОПИСАНИЕ ИНФОРМАЦИОННОЙ СИСТЕМЫ С ПОМОЩЬЮ РАЗЛИЧНЫХ НОТАЦИЙ**

**«Запись пациентов в частную клинику»**

Вариант № 9, информационная система из практической работы № 2

</div>

<div align="right">

Выполнил: Павлов Виталий Сергеевич, группа K3339

</div>

<div align="center">

Санкт-Петербург, 2026

</div>

---

## Содержание

- [Цель и исходные данные](#цель-и-исходные-данные)
- [1. Диаграмма вариантов использования](#1-диаграмма-вариантов-использования)
- [2. Модель данных](#2-модель-данных)
- [3. Диаграммы последовательности AS-IS и TO-BE](#3-диаграммы-последовательности-as-is-и-to-be)
- [4. Компоненты системы](#4-компоненты-системы)
- [5. Анализ и изменение BPMN-модели из работы 2](#5-анализ-и-изменение-bpmn-модели-из-работы-2)
- [6. Выводы](#6-выводы)
- [Список источников](#список-источников)
- [Приложение А. Файлы диаграмм](#приложение-а-файлы-диаграмм)

## Цель и исходные данные

Цель работы: описать разные стороны разрабатываемой информационной системы в нотациях UML, ERD и C4 [1].

Система та же, что в работах 2 и 3: облачная МИС по подписке для условной частной клиники (10 врачей, 3 администратора, руководитель, около 60 записей в день) [7, 8]. В неё входят онлайн-запись через виджет на сайте и агрегаторы, SMS-напоминания с кнопками ответа, лист ожидания, электронная медицинская карта (ЭМК), передача документов в ЕГИСЗ, роли доступа и журнал действий. Требования Ф1–Ф11 и Н1–Н4 взяты из работы 2.

Кроме обязательных диаграмм построены две дополнительные: диаграмма классов UML к пункту 2 и диаграмма компонентов UML к пункту 4.

*Таблица 1 – Перечень диаграмм*

| Пункт задания | Диаграмма | Нотация | Рисунок |
|---|---|---|---|
| 1 | Диаграмма вариантов использования | UML | 1 |
| 2 | Диаграмма «сущность – связь» | ERD, нотация «вороньей лапки» | 2 |
| 2, дополнительно | Диаграмма классов | UML | 3 |
| 3 | Диаграммы последовательности AS-IS и TO-BE | UML | 4, 5 |
| 4 | Диаграмма контекста и диаграмма контейнеров | C4 | 6, 7 |
| 4, дополнительно | Диаграмма компонентов | UML | 8 |
| 5 | Обновлённая модель процесса TO-BE | BPMN 2.0 | 9 |

UML-диаграммы и ERD написаны кодом на PlantUML, как показано в лекции [5]. Файлы `.puml` лежат в папке `src`, а картинки в этом отчёте строит сервер PlantUML прямо из этих файлов, поэтому после правки кода диаграмма на странице обновляется сама. Диаграммы C4 описаны на языке DOT для Graphviz, BPMN-модель хранится в формате BPMN 2.0 XML.

## 1. Диаграмма вариантов использования

![Рисунок 1 – Диаграмма вариантов использования](https://www.plantuml.com/plantuml/proxy?cache=no&fmt=svg&src=https://raw.githubusercontent.com/tomyork2005/information-systems-design/practice-4-notations/src/usecase.puml)

*Рисунок 1 – Диаграмма вариантов использования МИС*

У системы четыре актёра-человека: пациент, администратор, врач и руководитель. Ещё три актёра являются внешними системами, они помечены стереотипом «система»: агрегатор, SMS-шлюз и ЕГИСЗ.

Вариант «Занять свободное время» вынесен отдельно и подключён через «include» к трём вариантам: онлайн-записи, записи по телефону и переносу визита. Так видно, что проверка свободного времени одна для всех каналов, на этом держится требование Ф11. Вариант «Встать в лист ожидания» расширяет онлайн-запись через «extend»: он выполняется, только если подходящего времени нет.

*Таблица 2 – Варианты использования и требования работы 2*

| Вариант использования | Актёры | Требования |
|---|---|---|
| Записаться на приём онлайн | пациент, агрегатор | Ф2, Ф3, Ф9 |
| Встать в лист ожидания | пациент | Ф6 |
| Подтвердить, перенести или отменить визит | пациент | Ф5 |
| Получить подтверждение и напоминание | пациент, SMS-шлюз | Ф4 |
| Занять свободное время | подключается к трём вариантам | Ф1, Ф11 |
| Записать пациента по телефону | администратор | Ф1, Ф11 |
| Позвонить пациенту, который не ответил | администратор | Ф4 |
| Оформить визит: приход, договор, оплата | администратор | Ф7 |
| Просмотреть ЭМК и историю визитов | врач | Ф7 |
| Заполнить протокол приёма | врач | Ф7 |
| Подписать ЭМД и передать в ЕГИСЗ | врач, ЕГИСЗ | Ф10 |
| Настроить графики врачей и услуги | руководитель | Ф1 |
| Просмотреть отчёты | руководитель | Ф8 |
| Управлять ролями и журналом действий | руководитель | Н2 |

Нефункциональные требования Н1, Н3 и Н4 не являются вариантами использования. Хранение данных в РФ (Н1) и доступность (Н4) отражены на диаграмме контейнеров C4, скорость записи (Н3) проверяется при приёмке.

## 2. Модель данных

### 2.1. Диаграмма «сущность – связь»

![Рисунок 2 – ER-диаграмма](https://www.plantuml.com/plantuml/proxy?cache=no&fmt=svg&src=https://raw.githubusercontent.com/tomyork2005/information-systems-design/practice-4-notations/src/erd.puml)

*Рисунок 2 – ER-диаграмма МИС в нотации «вороньей лапки»*

Диаграмма построена на логическом уровне. Для каждой сущности указаны первичный ключ (стереотип PK, звёздочка означает обязательное поле), внешние ключи (FK), тип и назначение поля. Названия полей даны на английском, как они обычно называются в базе данных. Связи показаны в нотации «вороньей лапки»: две черты означают «ровно один», черта с кружком «ноль или один», лапка с кружком «ноль или много», лапка с чертой «один или много».

*Таблица 3 – Сущности модели данных*

| Группа | Сущность | Что хранит |
|---|---|---|
| Персонал и доступ | Роль, Сотрудник, Журнал действий | учётные записи, права доступа и кто что сделал в системе (Н2) |
| Справочники | Специальность, Врач, Услуга | врачи, их специальности, услуги с длительностью и ценой |
| Расписание | Смена врача, Слот | рабочие дни врача и интервалы приёма, на которые делится смена |
| Запись | Пациент, Запись, Заявка в листе ожидания, Уведомление | кто, к кому, когда и через какой канал записан, какие SMS ушли и что ответил пациент |
| Приём | Визит, Электронный медицинский документ, Оплата | факт прихода, протокол приёма, документы для ЕГИСЗ, чеки |

Правила, которые важны для требований:

- Двойная запись (Ф11) исключается на уровне базы данных. Слот занимается условным обновлением: статус меняется на «занят», только если он сейчас «свободен». Поле `slot_id` в записи защищено частичным уникальным индексом по активным статусам. Отменённые записи остаются в истории, поэтому связь «Слот – Запись» имеет вид «один ко многим», но активная запись у слота может быть только одна.
- Поле `channel` в записи показывает, откуда пришёл пациент: сайт, агрегатор или телефон. По нему строится отчёт по каналам записи (Ф8).
- Согласие на обработку персональных данных и согласие на SMS хранятся у пациента с датой (152-ФЗ) [9]. Сведения о здоровье есть только в визите и ЭМД, доступ к ним дают роли.
- Визит создаётся, только когда пациент пришёл, поэтому у записи ноль или один визит. Неявка хранится как статус записи.
- Уведомление связано либо с записью (подтверждение, напоминание), либо с заявкой в листе ожидания (предложение освободившегося времени).

### 2.2. Диаграмма классов (дополнительно)

![Рисунок 3 – Диаграмма классов](https://www.plantuml.com/plantuml/proxy?cache=no&fmt=svg&src=https://raw.githubusercontent.com/tomyork2005/information-systems-design/practice-4-notations/src/class.puml)

*Рисунок 3 – Диаграмма классов предметной области*

Диаграмма классов описывает ту же предметную область, но показывает то, чего нет на ER-диаграмме:

- видимость. Поля закрыты (`-`), операции открыты (`+`), так данные меняются только через методы класса;
- поведение объектов. У записи есть операции «подтвердить», «перенести», «отменить», «отметить неявку», у слота «занять» и «освободить», у ЭМД «передать в ЕГИСЗ»;
- обобщение. Администратор, врач и руководитель наследуют абстрактный класс «Сотрудник», его имя написано курсивом;
- композицию и агрегацию. Слоты не существуют без смены, ЭМД без визита, уведомления без записи, это композиция (закрашенный ромб). Специальность объединяет услуги, но услуга может перейти в другую специальность, это агрегация (пустой ромб);
- реализацию. Классы «АдаптерSMSшлюза» и «АдаптерЕГИСЗ» реализуют интерфейсы «IОтправкаSMS» и «IЕГИСЗ». Уведомление и ЭМД зависят только от интерфейсов, поэтому поставщика SMS можно сменить, не трогая остальные классы;
- зависимость. «СервисЗаписи» использует слоты и создаёт записи, это показано пунктирными стрелками «use» и «create»;
- служебный класс «ШаблоныSMS» со стереотипом «utility». У него только статические методы, они собирают текст SMS без сведений о диагнозе;
- перечисления «СтатусЗаписи» и «КаналЗаписи».

Кратность связи «Слот – Запись» здесь «1 к 0..1»: в модели классов показано бизнес-правило, а на ER-диаграмме хранение истории.

## 3. Диаграммы последовательности AS-IS и TO-BE

Основной процесс системы: запись пациента на приём и подтверждение визита. В работе 3 это блоки A1 и A2 [8].

### 3.1. До внедрения (AS-IS)

![Рисунок 4 – Диаграмма последовательности AS-IS](https://www.plantuml.com/plantuml/proxy?cache=no&fmt=svg&src=https://raw.githubusercontent.com/tomyork2005/information-systems-design/practice-4-notations/src/seq_as-is.puml)

*Рисунок 4 – Диаграмма последовательности AS-IS: запись по телефону и обзвон*

Участники: пациент, администратор и Excel-таблица. Узкие прямоугольники на линиях жизни показывают, когда участник занят делом (активация). Фрагмент `alt` показывает два исхода звонка: линия занята, и звонок теряется, или администратор отвечает и записывает пациента. Между чтением таблицы (сообщение 3) и записью в неё (сообщение 6) проходит несколько минут, и за это время ту же строку может занять другой администратор. Накануне приёма администратор обзванивает пациентов в цикле `loop`, пока есть время. Если пациент отменил визит, строка удаляется, но освободившееся время никому не предлагают.

### 3.2. После внедрения (TO-BE)

![Рисунок 5 – Диаграмма последовательности TO-BE](https://www.plantuml.com/plantuml/proxy?cache=no&fmt=svg&src=https://raw.githubusercontent.com/tomyork2005/information-systems-design/practice-4-notations/src/seq_to-be.puml)

*Рисунок 5 – Диаграмма последовательности TO-BE: онлайн-запись и напоминание*

Участники: пациент, виджет записи, сервис записи МИС, база данных, сервис уведомлений и SMS-шлюз. Пациент сам выбирает врача и время. Сервис записи занимает слот одной транзакцией (сообщение 8). Первый фрагмент `alt` показывает оба исхода: слот удалось занять, и пациент сразу получает SMS-подтверждение, или слот уже занял другой пациент, и виджет просит выбрать другое время. За 24 часа до приёма уходит напоминание. Второй фрагмент `alt` разбирает ответ: подтверждение, отмену с предложением времени листу ожидания или отсутствие ответа, после которого МИС ставит задачу администратору.

### 3.3. Сравнение

*Таблица 4 – Сравнение диаграмм последовательности*

| Что сравниваем | AS-IS | TO-BE |
|---|---|---|
| Канал записи | только звонок в часы работы регистратуры | виджет на сайте круглосуточно, телефон остаётся |
| Участие администратора | во всех 11 сообщениях | ни в одном, подключается только к пациентам без ответа |
| Поиск свободного времени | администратор смотрит таблицу | сервис записи берёт свободные слоты из базы |
| Защита от двойной записи | нет, строку могут занять между чтением и записью | слот занимается в одной транзакции (Ф11) |
| Подтверждение пациенту | на словах по телефону | SMS сразу после записи |
| Напоминание | звонок, если хватает времени | SMS каждому за 24 часа (Ф4) |
| Отмена визита | строку удаляют, время пропадает | слот освобождается и предлагается листу ожидания (Ф6) |
| Что видно руководителю | ничего, следов в системе нет | статусы записей и уведомлений в базе для отчётов (Ф8) |

Главное отличие в том, кто выполняет шаги. В AS-IS каждый шаг делает человек, и процесс упирается во время администратора. В TO-BE люди отправляют только четыре сообщения из 26 (1, 6, 20, 22), и все четыре отправляет сам пациент. Остальные сообщения передают друг другу компоненты МИС.

## 4. Компоненты системы

### 4.1. Диаграмма контекста C4

![Рисунок 6 – Диаграмма контекста C4](img/c4_context.png)

*Рисунок 6 – Диаграмма контекста C4 (уровень 1)*

На первом уровне модели C4 вся МИС показана одним блоком [3]. Вокруг неё четыре группы пользователей и шесть внешних систем: сайт клиники с виджетом, агрегаторы, SMS-шлюз, ЕГИСЗ, онлайн-касса с оператором фискальных данных и IP-телефония. На стрелках подписано, что передаётся и по какому каналу.

### 4.2. Диаграмма контейнеров C4

![Рисунок 7 – Диаграмма контейнеров C4](img/c4_container.png)

*Рисунок 7 – Диаграмма контейнеров C4 (уровень 2)*

МИС состоит из семи контейнеров. Все они работают в облаке поставщика, его ЦОД находится в РФ (Н1).

*Таблица 5 – Контейнеры МИС*

| Контейнер | Назначение | Требования |
|---|---|---|
| Виджет онлайн-записи | встраивается в сайт клиники, показывает свободное время и создаёт запись | Ф2, Ф3 |
| Веб-приложение МИС | рабочие места регистратуры, врача и руководителя в браузере | Ф1, Ф7, Ф8 |
| Сервер приложений | вся бизнес-логика: запись и расписание, ЭМК, отчёты, роли и журнал | Ф1, Ф11, Н2 |
| Сервис уведомлений | фоновый процесс: подтверждения, напоминания за 24 часа, предложения листу ожидания | Ф4, Ф5, Ф6 |
| Сервис интеграций | обмен с агрегаторами, ЕГИСЗ, кассой и телефонией | Ф9, Ф10 |
| База данных | пациенты, расписание, записи, визиты, журнал действий (модель на рисунке 2) | Н1 |
| Файловое хранилище | подписанные ЭМД и договоры в PDF | Ф10 |

Технологии на диаграмме указаны типовые для такого класса систем. Конкретный набор зависит от поставщика МИС. Третий и четвёртый уровни C4 (компоненты и код) для готовой МИС клиника не проектирует, поэтому внутреннее устройство сервера приложений показано диаграммой компонентов UML.

### 4.3. Диаграмма компонентов UML (дополнительно)

![Рисунок 8 – Диаграмма компонентов UML](https://www.plantuml.com/plantuml/proxy?cache=no&fmt=svg&src=https://raw.githubusercontent.com/tomyork2005/information-systems-design/practice-4-notations/src/components.puml)

*Рисунок 8 – Диаграмма компонентов сервера приложений*

Компоненты связаны через интерфейсы. Кружок на сплошной линии («чупа-чупс») означает интерфейс, который компонент предоставляет. Пунктирная стрелка «use» к кружку означает, что компонент этим интерфейсом пользуется (требуемый интерфейс).

*Таблица 6 – Компоненты и интерфейсы*

| Компонент | Предоставляет | Использует |
|---|---|---|
| Запись и расписание | IЗапись | IЛистОжидания, IУведомления, IЖурнал |
| Лист ожидания | IЛистОжидания | IУведомления |
| Уведомления | IУведомления | API отправки SMS |
| Пациенты и ЭМК | IЭМК | IОбменЕГИСЗ, IЖурнал |
| Интеграции | IОбменЕГИСЗ, IОбменАгрегаторы | IЗапись, сервис приёма ЭМД в ЕГИСЗ |
| Отчёты | IОтчёты | данные из общей базы |
| Безопасность: роли и журнал | IАвторизация, IЖурнал | – |

Запись из агрегатора и запись через виджет проходят через один интерфейс IЗапись, поэтому для всех каналов работает одна и та же проверка слота. Все компоненты пишут в одну базу данных (контейнер на рисунке 7), на диаграмме она не показана, чтобы не загромождать её.

## 5. Анализ и изменение BPMN-модели из работы 2

В работе 2 была построена модель TO-BE в нотации BPMN 2.0 (файл `to-be.bpmn` в работе 2) [7]. Её сверили с диаграммами этой работы и нашли пять мест, где модель расходится с тем, как устроена система.

*Таблица 7 – Изменения BPMN-модели*

| № | Как было в работе 2 | Что показали диаграммы работы 4 | Что изменено |
|---|---|---|---|
| 1 | одна задача МИС «Создать запись и отправить подтверждение» | слот может оказаться занятым к моменту записи (рисунок 5, первый `alt`; уникальный слот на рисунке 2) | добавлены задача «Занять слот, если он ещё свободен» и шлюз «Слот был свободен?». Если слот заняли, пациент возвращается к выбору времени |
| 2 | после звонка администратора процесс сразу шёл к отметке прихода | по телефону пациент тоже может отменить или перенести визит (рисунок 5, второй `alt`) | ответ, полученный по телефону, возвращается в шлюз «Ответ пациента?». Если не дозвонились, визит остаётся без подтверждения |
| 3 | не было ветки неявки, процесс всегда доходил до приёма | у записи есть статус «неявка», у класса «Запись» операция «отметитьНеявку» (рисунки 2 и 3) | добавлены шлюз «Пациент пришёл?» и задача МИС «Отметить неявку, освободить время врача» |
| 4 | задача администратора «Отметить приход пациента» | вариант использования «Оформить визит: приход, договор, оплата», сущность «Оплата», внешняя система «Онлайн-касса» (рисунки 1, 2, 6) | задача расширена до «Отметить приход, оформить договор и оплату» |
| 5 | одна задача врача «Провести приём, заполнить электронную карту» | отдельный вариант «Подписать ЭМД и передать в ЕГИСЗ», поле «signed_at» у ЭМД (рисунки 1 и 2) | у врача две задачи: «Провести приём, заполнить протокол в ЭМК» и «Подписать ЭМД электронной подписью», после них МИС передаёт ЭМД в ЕГИСЗ |

Остальные части модели совпали с диаграммами этой работы и оставлены как были: два канала записи, напоминание за 24 часа, освобождение слота с предложением листу ожидания.

![Рисунок 9 – Обновлённая модель TO-BE](img/bpmn_to-be-v2.png)

*Рисунок 9 – Обновлённая модель процесса TO-BE в нотации BPMN 2.0 (файл [bpmn/to-be-v2.bpmn](bpmn/to-be-v2.bpmn))*

Номера комментариев на рисунке 9 совпадают с номерами строк таблицы 7. Дорожки и исполнители остались прежними: пациент, МИС, администратор и врач. Новые задачи МИС отмечены значком шестерёнки, они соответствуют операциям сервисов на диаграммах последовательности и компонентов.

## 6. Выводы

1. Построена диаграмма вариантов использования из 14 вариантов. Каждый вариант связан с требованиями работы 2, проверка свободного времени вынесена в общий вариант для всех каналов записи.
2. Построена ER-диаграмма из 15 сущностей. В ней заложено правило «не больше одной активной записи на слот», которое обеспечивает требование Ф11 на уровне базы данных. Дополнительно построена диаграмма классов с поведением, наследованием и интерфейсами.
3. Диаграммы последовательности AS-IS и TO-BE показывают, что после внедрения администратор выпадает из основного процесса: в AS-IS он участвует во всех 11 сообщениях, в TO-BE только в случае, когда пациент не ответил на SMS.
4. Архитектура описана диаграммами контекста и контейнеров C4. Дополнительно построена диаграмма компонентов UML сервера приложений: запись из всех каналов проходит через один интерфейс.
5. BPMN-модель из работы 2 обновлена: добавлены проверка слота, обработка ответа после звонка, ветка неявки, оформление договора и оплаты и подпись ЭМД врачом.

## Список источников

1. Задание № 4 «Описание информационной системы с помощью различных нотаций». Дисциплина «Проектирование информационных систем».
2. OMG Unified Modeling Language (UML). Version 2.5.1. Object Management Group, 2017.
3. Brown S. The C4 model for visualising software architecture. URL: https://c4model.com
4. Business Process Model and Notation (BPMN). Version 2.0.2. Object Management Group, 2013.
5. Навигатор по материалам лекции «UML: диаграммы структур, поведенческие диаграммы». Дисциплина «Проектирование информационных систем».
6. Документация PlantUML. URL: https://plantuml.com/ru/ ; документация Graphviz. URL: https://graphviz.org
7. Павлов В. С. Концепция информационной системы «Запись пациентов в частную клинику»: практическая работа № 2. СПб., 2026.
8. Павлов В. С. Разработка модели бизнес-процессов с учётом внедрения ИС: практическая работа № 3. СПб., 2026.
9. Федеральный закон от 27.07.2006 № 152-ФЗ «О персональных данных».
10. Постановление Правительства РФ от 09.02.2022 № 140 «О единой государственной информационной системе в сфере здравоохранения».

## Приложение А. Файлы диаграмм

| Рисунок | Исходный текст | Открыть в редакторе PlantUML |
|---|---|---|
| 1 | [src/usecase.puml](src/usecase.puml) | [открыть](https://www.plantuml.com/plantuml/uml/ZLLBJnDH5DxFhxXXfGaGMv1N2868ia9DAXlZPcm7Q6XdI3kDhvYK5aK3eO8QZ57Hk3QffGC3VV0Nxlr7VkVSpZ1ZmRZezCnvVETzPhRecWMtbC-9Kj5AcqNBAAvbxNMpOEP5th6Tz6h1oLl2BPIYakAgcN6UPEqLiMpcOZOPQzaivTmxZksciiyjaHY92DVDz9gvOgNSPpbB5AoqQzehESl8MSkkS1rHoAwikYAJ9KdMiGt3JBjEGGp8GrbNhwKlFTbHbG5X5iNzkGUXz9rioZQa7Uch3LLHPMXNP5ULMNDkVZ6YUGIf9u_Y6WiBOdfQRMXpYDkoFZCJ6AKMKqFgZMofNNd2wc3yGrtki_yjLfs_TolaVrTLUIQxie5V4xPasL8xhBSuTpVK-oZVoq_oXpnWoUs5XvSvCyBYmU8BwGk0jtGHGFdY6jpy1WUXW5TNjK4XpsMN7_1_Je1GzAuFY1U629eFj0DPxqbH8xK3jpL12B14PhxQasq1Y0vXorFPuJ2N4Z6CVGwMxOLi20gCE6HtZFYQiAHcrRHjCcPxIF71kY4z-EDAgHqEtkFUTV1FwFuZ6r101YfUsopoUouXEQ4NxM2apq5BLL6NdlPvpECnV3AKzCW3vyugUiJgMgI1H_igrr4r1aNv6jm1AdO7JmzHSVpj8EsR_oexHHMPULb7BDG-FJO8T9DweAeQQgmlmHDstxb8CGAcgeD0E-EoOGVKjZobB3rTIAf2XIgheSTZqD_8Bz9ezrLwYWBa0Nb5EQDXJVmVwO5NvK7g_JdF8vBHq1Fng67SHVfjYe8gfHtymdX_retGAz1b9xiHr-H38qvUKb8qEr87Ta8Mj8gjo4m7GILkz4zZl34KqGSTKJ2JpSYin_TtAH7VZA_Gr3Ug6yHqn0TZK-yjS1lwW00MRV459dM3vXMrz7kGoVyf7BrigJqyjtjcyJNuoRdNKSPMCBDbtemQTLVdTmpdPHxw5Ys0uDKuvJPGzKzxmAF6IyF0HHP3GtG90YePKYCXDMhGjTLwT4XxlFb5fiP2QZoa9WnZQP8eEgPepmMP-8l4hGIP998EAXA-84S34hGO7fx1-eafNDQidSwLCXPEwjB85VonA_X9pKymtthgMdQ6BhFjk9PuxBYkanVEihvkMZeLd1hU41JzBN-Aklt70anO1GT3doDUKLKn02J8Xp4B2jzjumy0) |
| 2 | [src/erd.puml](src/erd.puml) | [открыть](https://www.plantuml.com/plantuml/uml/fLZRRjj647tNLopob1GsaFHH288OlhH2RSk8rHHv4cXnRMt3Yq1IJfsuW2z97DHjZQIN54MHDaXV2p2sP2lMxHUMVzIPMP8YHLeAa1VRuCxkpfmvSsRMTrrFSxocQJ3kw0NteR0QcgEPpBGjkrPtR9Cppsdon8fRrtJxaR2ssAPckCaLdMzgJSDRiYrlNJpcxDRdXRhGEQi9fsRmGe5Rdl1ss3NvZnp8Rl3ZDQQvx5vvUP4zAJ3s6HCwAp9XUUpsxRMlxjo1RxEpyCFIm8aYszQSMbrps7NPbxwyaAVmioyxidq3R1hSCONh2jjomTJZttbWDmpsm0Ric6p9GR0V70I7SYZz6uNl4ywyXQM3O0-MMdJU9RcrkBAsN7wmECKrnpPuDR6sfDOscuPHpRZzh_n3la5d3NjBMAcbBW1o1dVtSLcuLQtcYMtSlM7R1gpxyZ8uWFLJsKQRfFk_1uSG9aBInJ3RyWC62fOT-O4YcVjweLIfBfU_I8Qo8RQoqN2pOTWxF2yYTCYsgfg7w0gJ0slC1ZXsIOwt4DF8A1bOS0Ik35YmJvvrqKaqj3U-vJMlwkqqKWXHY4C6HxuFVW1xZDbFs2Szlvwq6a_eKBQ3vt2MZom3R5Jk5T_MrnRdItFBbGUVIhhabQ-GQS4HNR1Gdg-Kxqq-VGBIReFNX6PuEtbhOikgrhZZfL3RXsZt4BlWAT8N73bWmK-0Dc43dWt0PG11Vc20p01ICGJRVTb9n_0EFdMX2iwahu1Ql7U_D3-b02Pv-p5rgpSTZPXbKaMepBR0zmu4r4wdRuR9NbGZ3KVKy72hQNBu4r1uZgMHhUsU-ipagKfH5DoNfQNAvD1qk-RPJavSZspdOLNNFBoVVg77ViHLqjCgraXOAYfml1dB74sufOyP3AYG-cGKO-FOjfd23r8htoC2aF0CvxieOogsvN9bQgsxTR7fvL4CtNUpXPuD8SSeDmnOz9hk66DFiNo9Yv0UIEm5xWXEWeFmxqjWzF5ua7-33rZMi2KCTMskKbfSdPB8AMgy8HoldfzFHiLphhm4IfuGzUgsDIvRg6rjAB-1OYStDM4aJVWiVg7TUhK6JGfYoi07iA2OWafYSSesKyH5dTkZp4E20PX31a3ygYvoJJSwBcuM-SUihwodmNmDHv8EXBeujxPMBgrMLiRWp2LF0seM8yYXZs6dTLgjW5U7ghaIXG1Dw0aGLHkWxR14U-j3rfyf2YYHWdv6WN9d6oe-vyQQmo5dUdLZ9xMYS4WtTk1M6qKEhnpTG8tJ1niI5qBaWBG2EbUmXvT33YsB6sCKzg7J8brzUKQHd4LRPbYM4Rb5C00lMbGg_amepTIvGSvZqk4AvbtfMFG59vjEy29uARipZFJW1FPTAWMA4BcwMRFqvHbYHAU1QZBIOfmesengeHFkWceWtdmpLweibzO_XJJvIWiEz-X643i6DN2CFG13FwGC7SlUP69WALSt7TBGiApFmo6aBNkmdzeXOjr1v06J6z4kpnxj6Ih1ooOmoLfAIaAtnZ5zHvCR3A4GKbU9YMmJVAlbIccfD0ywLbwT2g7MQDZmrOnXJ1KPjYPDU8PmhrY5GLrFHP1FEN2DIENJkgeAF_u-3CksgtAJqFayJIFkHdEuYfpWrBa10wwpKyqh3CGFP_LWFnxSQVybZYpG5td3s9aG1qWAbOLABZQBby5-gemwSTaSgC-uCPEqLs1tWOC89Uf-QRrK-SGCKOjiALc_6EalpSwE0u3a5EqfnT0BJgAgVqPdg4g7bvO3KtVLiiS6BSmRH4_uGSqFiE5Y5jGkc3ury2hnL3fNhHtBZD8Zj2tBTk4b8chwhPkfmriqM9_H9HSaMqp-9V-KBsTltLIZ6NThZcXuwSUO6lxK615tqoJS_urFhAf4Uwf9KEFlWsvTuiD6nGMzK2KqJD7YoiBK16qBLrnH7Y13cIS9lQDQcUl2KG_6yRoK9OTiFvm8jeJxU2hP8yQs2AKEoUzlyXUOLDxArwDZ7Burbl6m0OrwrtCIjHZ4c11foD_0ZLqrweJZr8EFwlyJGDHCkqd3o6WotoVSUWepatjrMyyy2x39796tg37uXjcBK7PuZGERhkOu4IhiVGrDJAwXGHGo4Xsme7y_xExEpjfFHc_-8ilGrI_4gw7rw5rTP0cHwaBp134PCz-DdeL5bXZcVAL0qTC40YgCdgVXDV4-o2Yo3y_E64LlDR12cUm6FzCCZhRX_iYGtZsvJXJK6XhkFb6FY28Bt-qWWX3W2S5IeAK8XCJKM4oCyOLeCh_QJedVCRq7s-hyGXH7_gu1ZOyNOtj6GDivcqQJ3dI1Z5lny5ACdiRARCoFf5aVs7nEE4J8sXcRKt1H3UtzGjATq3JLyqCNXwHwf-5pOnHTV6p-Nl8QNkrHkg_epsal525LGmkJGPqpU96uM2t7bR6WMFwKsaWlOddMCfAGugZKZcX66fry5nwFy0_7mly0) |
| 3 | [src/class.puml](src/class.puml) | [открыть](https://www.plantuml.com/plantuml/uml/fLXjJnHN5Fu-lsAodnOBHFgH42AjDY6fZGccVXwN0IRkpf2TeGs-981Lcs0BMgmjAY_Qf7unNPPTGN3Nlt3d7_KvvzuxS-_iY3QDqUoSUywvv_KvvteXJhncijIekxMw5yTEV2C85xscrt0RKHZL5ffHmtUJvf9ldCGBtcpqOn3EktDUFJPFMCTKaZI3wqk9FrsBmfdWfk-UDrXc_JblgPvy4uK9durzwJZUzJXfUhL4ohiLiI_wwLgwajuL7T4Jn-AaudgnUwcnM8-MVT-zvRZkY1lCkkDk42RyaVu4jZu8CxWyd6UQE1LzSGXwpwQdAw2VfWz15Nlo9-XVkAADZtVfcZYkvgB3hlWWMbfa23BNewZkt74SRUmcZ7nFhE8uNIMpmRu61rROwAdPHX2onRZWIBIW3Mp4aZuKkz3wKdHnMnSEz4KllLlbw-v3NnUVQyCkc4yf7FXrbtuZA8UYHOQ8frgTTW1iCALBBaZzCEOulGVDdMf-kNH3FCOTHyGePJyGBwxSOCaTi9wobR2ehJd96jp_7d-a1HcRQ9aXUSn1UC01k1ZLagYfSWO7kiWhsKS9Es7HDsBNJ50M9qISWwez8U_wa07Ti6b8cKzEci6jfh_0pCwGQTSUZ2VvDZD3c6AVFcGxBtkXD-ytTQfwq2ApsLScx5DePOhQqZ_KHaSwFom57i1k90jVqiuUKwY2knmkfGB1ocn6Fi4aRzZ1lm_IH-cQTA_3jTVblC1U6N3DOhgrpsnKCoro1nVqsNRfsCoYNmkyUhAiSa3t8tHjRLaUUqFbgxpKf1A_-KDGyp-fWayx248MtDmQyLprOjQqzsKqG9g5ZGtFwgjTim_OY2jU4lXXyhdzBotGhLKuM-K6fzfTvJjsnHRpNFGI_shGy4iR5dviLFzBGxR9SzNiZyKpYH3echUKNXazqcZeASavjAOR2FQ9tMHPCSa4BGHpEZAwAfKxMSfqVOAkN1mfgLJh57UA0mOte8hTfHp28taNjmT79Lsldfr_SkdR84ucjCIaxHJJf4lrA34Aph3UID97FB0uiYGWpjo6-QU-KBSa9LnXO3K3UuMjgumR1nexYCCqtKY-HFx5nGZbsSWhbgD9hNDALcphZrnI77_Ita5UdGNLINO1Con2lCqrbTkj3edOvUIkohdN8tHCryKx7PWXQx9eFAuEbG-S5_ZDfGgKB0P7rp07vveN97LKWOwCKVDYtwfRysGtoxuyQ-4YN0szqlSyMzBlUndERsTjMpR2Nr5ymDc7CwVIIz5bEx-Bac0kg05ueb3RojYi9sYdJ3ZTK9M9csckji0YZqggLsMdq5sMh8nv-ZFwwLTn1CPf6WJPCO8wStd6YdSstDcBxuCuo4BTvfo_HpgCzQ1OEjnoVSxj2f2Hi9B79jquWFOqTmwP_mWzlYqUZPqlyCXv8PjOHQW89eJIq8vDYcTkMy7A6sZSKlEGqP09fgjCa0lYvOl579b6M2j24UpjhXDFn6_Y3_J0qq9MTCjqCb3FEEtyP6GhBSQ-f2RQie4F-N9bJ4JLv1yOW00_0v7LMVeRPfsOsR5WbJZQxBg186p3Lr5qWvRvYObO3ld9IRK4MOZN0ofqJPJFbg2pnrS1wqicXm6Sdxdz3XjG-f5DM1nmSnn8SDVhbUmqQnSUDbfmA5-5kpp5-ZIfMLZDRjm_CBqri9W1Vyrtd_9SMaTpoe7MYA_wUCIWwcA4Uoa9wa6od8Nx5jvYIL2xKqJjjxXCOTB05c_KPYxUK-kpV9MqpXQ5qPXIVdFEmtfNAGCMjdqQnklTk0IQh5LhMAvU9nImeU80svBhWD9_N7n9mKGIJbTmiMuelU8qugbPRp7nzMi2p1rALRewTMNwq_3vlsoqOfGrjmpDfVaWlgc3Kq08_GmfRKlBuO9MLchxM_fwse7aeKhoaMgUuxDHgzGcFrng45AKxneo0IYm9La5C7C7vrjmuONO9C8k25jupH8YxedVyVk9Fje1-Jb_Ficvz-3hQx4gdj4ddVm3qMsSvhQKRaXioTSBNXZwTMtAflXJlAIVcmZX7WTo4tVkY3qYlWJX6Vx-1S8BKf_zHyB4xP4H-K8lqEIZjK1KBqGdVr1LnYfkX9FAsEZekKhsI1ftkMvGkxoJ0bWSzGgkd6V6aP59biqqPUTZwb3ooQL-t3MXZDN90-8-PrnF-_AuosZ12pWzLnWD73wIobatVfdhwNXXbI8n0oqS_V0gc5TGaKkiyzEmAormT5YC-srXnrIKEINPp0LiW2_tXZSSH-uv1GtO2eo3dAvcxyUSopRKSRqvjFZTdT7LpUMcifGrHXI2MpwCZawgfXeWgmftz7HcLfbWJ8uOGzewibCnCL5h-fWoOBAC8au6ybp9mBarf78-sgrON89TVc2WykZeRQdViS1BafdaNF33MVnle_Cl) |
| 4 | [src/seq_as-is.puml](src/seq_as-is.puml) | [открыть](https://www.plantuml.com/plantuml/uml/VLKzRnD14EttLunIsmMYGmh21NH8bcXI8A73sIGdxBlWEmEYIcm883u2DD0GXA15kXXVE9pO-Gkp_uWtiyRPIu18_ZZlp9itRzvihcLvrCy7lIvbzlwTA6l6cSdknSbsr8zwr4kJjBFLJtkMylx01YVPLhIUFeoJJTg8kbbuicutea4tlv4c-QtuiQLBbyCqUtzWauwzQRCishIjRhoPKCSckUsRQ92doQ1t5rzDrCdJFgtmPoxS7bTSyimDLoZAgBqyUyiJFi7PZ2ktwuPk1x53dhiTZMiPLCpZJhmT9JcjN7_KiTqcpWi-v6Dax75nEz6SNJuL19m8qhvchndJfkPLQj4LuWyyvZaEvpp5qqy4BX9Gz1LAxnDFYSSAzioDJDJDIMfuF9ynS_jIt10bQMufVM3xr6vSm2S-1SmSxoFtGhechaXm-0UwBULhMQF0iyRj10-1JC3W4YWbuiQ-A_qivQWIOWJqfwWo0SRGMCoFSFuFDGblGm0WNRBH0GOGFuZGHGiFBP5fJTeuGC3KxRYN8eiA841BORXe2Fs2VmaGQOjIw2KwMbI405o51TRmi4RDFuFuea8TAdEHg_JW9P-8pC0cj337wuyEWWcLJgG5OG6uTLj3L_fj0V-iI1FmdlEH22DD1F1GRK-1HqXhXwJc6Cwn6gawSuIoMQRNX7eV-eVu6t_aWmP1bH8mfNiYPY0_fLq-TYF-uKR02bHI3cgaVhovbLEwuP6_8m2XHpL95yclPPm19TZcH5jLNomzAemcc2AgulJNVunnHOod9SRgjwctAk1yjqjXPLuB2-rupvsJLhIILXMgS4_hOsePcwmRixfA_0bififqv3T1wbVk7GWMjBfgJ20oZ5MJ-MnfgiLqv9VnmXX1jMwQRiiEYHiHLMhN5mch4t_wrQqPALZdfXh-L3rPwNTPnb8iBdV4kRKzlsSrcuazA-ZupWqRFjJRV3_Sw-NcpzJtbOw2ADtEWnJX_hTm3Grz-XN3AdIFjVyBEQgC-BJkI_dxYpSFGEXiVN4bkUT0AVssXAuKYQOYcHXtEMM_cWLSMRWtYxx45tZN-qi39qXRZ4Je2hPPqj4xj-KNi49OvJMN7WgHrJCvb7lJZ__Cj4To-VhhtFYoygfvz1f-mRzHyni0) |
| 5 | [src/seq_to-be.puml](src/seq_to-be.puml) | [открыть](https://www.plantuml.com/plantuml/uml/XLPDRzj64BtpLonoQW7hqAId02uImAXF4Gpee4k0WfPeMwX49XBL0Zr5TDCMi5l3GO7cqBWGq5ikZ29Qj2XIW7x1xZ_gc-7NahBSWmN9kpFpvhqtGpuRkURG7G_wOcIz_ivr6iUMCVg-PxyoX-P031pRwPmDdO4btE5OFncTcLtdnvvzAaxC_aW_wLedvhZlVklORgltaoM-UgA7MQ_7bjsnNbYZaNbgFU_tJctHiMpN6Xhcs7NiyU0ONmspupf3yKZ-8ttrYmnb86FbFHBcI1mPoEJsEhrNfktYnZkSpkMj39Gdv4BwSYr3DP7XIrl6qXVuwiixvSc0ezkrw2dYtiWPXTIZ_vRlvPI3MaRNTCrZSsGXuXgNS56Wg8yAiRfGRokt3nueeSxn9K1e8bSoegw0_guItgo6jrwq6ket6Qa_v8BF3mtZI3I-4MtnLCXtwa9-GdPVUUgIUbsZ6F7b8-8IsHCreQCz8MTyxLT27W87xaP0yrcT4zUz7qpN0ZbjojoYp7yH5mX9Y8qy-mouF-5lJctBWFuLuOQdBbxQN-GLzhJiqaVbDHCGKjoNPR6MqQ9Y1rJiGwPHg6MahuaW-DmTfGHfOlEnWWCCRYBZG3HotDDCmKGkYsJuCQDgEMjJlH5y1YaxWLofAwDhQH1tCLtU9sP9KmOQ2lalXBnXYc4vabZzZ0hn7ZIUbp8be2R2pmbPMx1H2H7b9ro8NQfp0VV_AMDDb2akBOeyfL_L9VZFksN6jQdPqcF9neL3KZAP-asqGnhoGQokSk1P1UQK7BQ4HjGy3a9g8HPrUSWPAT4OHeyxZ1dvaY2gAzJjkqNgj2akADJlNERkdZ0alZE4gEXUZz-h4CIigxTP8Xey7mcupsRXT-rgodDshM2cYHzDYZb438qcOj0SSCxOvBTfpmGGDmyPtb5wzQb8XMC9TFluY7z37292CrypXPVxJyUteoWXRHSbOPw4fLxaTjaDrS86BoM0KMx9bQKIX93j4s82g-wYeQmgyI5rGgRuXCLZ9EHpf0sHUCMbDHNACSk8sKOXarf_V7LEe74ppEUoCgOvxjgCMtQtEkVQZxPXxEypt-Bnru8M9iq8YGUdqqOCrJNm-s9_tp0AB_0AM_DQ3tcucDXYXqq0As8rLlHisNnaTKenvYd-JKIRWqy31XldYmLBJdD6nLWDhhTLswXuYMQiAbpT3u0W8p1yL6wR4hROZLWVZrO-KWTfVB6wAyzMIhR3mPokeWnRiuwS5kGgSozHbcwVTKwQkkPXUg2JBNRp93YzAPF_NuStbMKNrfQa3dDhOLUMptrMBZTYn14UFH3uE5jCs9qFhQRwdFeqkfYz8b_wpAddgssWUxH8CjcyRA81yKan9pc8R1C4kLfP08vj1xc6lTCpLpWdwJr--SaUzVoYvF5MpFmSPZk4TcT2yun7wOBFyR91fAnvMvCE1T6Lrl6AGmF_31zuppN-0m00) |
| 6 | [src/c4_context.dot](src/c4_context.dot), картинка [img/c4_context.png](img/c4_context.png) | – |
| 7 | [src/c4_container.dot](src/c4_container.dot), картинка [img/c4_container.png](img/c4_container.png) | – |
| 8 | [src/components.puml](src/components.puml) | [открыть](https://www.plantuml.com/plantuml/uml/TLNFJnDH4BxlN_7IanvA8aVID62YoHuqnXwyU5dQntP3TvVilaR1c20cQW9Hm1yGDHZYsQI0fSNQyY_C-u-S7stTFk3IxCoR-UQRR-QzBkOco4mxRgbw6g-bYKvCxkMhKR8MP46iuZH9wyqiZRKoMLiNJl9cq4YVHKceLe9MNZnfw9MWtJBtqyJKeWsjximN3gTLQcQzfHKMdlUygLELO1_wy1lEeMkt58nW20Fem0KCoz33ZqlesrVGBwaWLq-YHgYDazo5ap9Ssar46M0wuY147xeAliCX74kYNfx9seKpJEZ26NJi5epifjtckAKmL9MAVcvqbWIjQjNpCbqtGH8YyH8S8yLDEALVTKt5Ysd5IYLlB-VhkT5njQfUU4eLYnzCkh8x2leASJhOeVJP4UvCvcwQhZgftpYDPJfdrJZUVf0cWyWuyJyG-Wq1mj1ksMqg1x-GvLTEk1TdJlnFwWvXH_0NM-iMm1-c9bfneeyGywtT8sIEUQpNd8WznEWXsYMtE4IbaRtTMNYQODSZBD5dIkVsDTf3x6R0G3LTTu0EgG4Q6Aj5BSb6-8dHeOV1jswhab-KLex76ihfM3qukaOyVwoUHFxNo1UHn7spFFv47mbqbV556ZdSXLDPEYJHasucA4jjqvp6VN5KmTD6WUCHd20D8l4PFjBUmS6OSHZb6zU4tRJqFcwzztBcJjOUrChs7GpiU-Z9HE9yzc8KXpDRdylF1XEJfKS-hYqMfelJGI7_uEInZb10V8wQtZ6SrFYEsJtatv6z_JHHCsvu7WzNbSjoKNY0PF4WQMnaqFHaDcJ9a6WOPD5CM74oQEL4uAabZQ0bIqOo5InIX2AHEFFXQgoy9y-KcfkhoWAg1TN6zn8VePjznDTn4Kt7nMp5Hsp4Xn_YObpsiHQkKsHmlTBpk0wbNOabQiAH1N6SnNoMvagF1IyB9Lwfm5wIKfoBEcdW7uJt3m00) |
| 9 | [bpmn/to-be-v2.bpmn](bpmn/to-be-v2.bpmn), картинка [img/bpmn_to-be-v2.png](img/bpmn_to-be-v2.png) | – |

Код PlantUML можно проверить и отредактировать на сайтах plantuml.com и planttext.com: ссылка «открыть» сразу загружает код диаграммы в редактор. Файлы `.dot` собираются командой `dot -Tpng файл.dot -o файл.png`. Файл `.bpmn` открывается в Camunda Modeler или на сайте demo.bpmn.io.
