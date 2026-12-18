# DM e.karasev ↔ g.suleimanov (March 2026)

### 2026-03-13 10:41:10 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Мурад, привет! Смотри, вы когда постите в Kafka сообщения, то id сообщения всегда у вас null. Вероятно, это причина неадекватного чтения. Скажи, насколько у вас трудозатратно заполнять id сообщения уникальным значением? Например uuid генерить на лету?

### 2026-03-13 10:44:07 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

Привет! Имеешь ввиду ключ сообщения самой кафки? Ага, можем

### 2026-03-13 10:44:22 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

Это блочит сейчас препрод только?

### 2026-03-13 10:44:30 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Да, вот это:

- attachment: `image.png` → `files/pz4xhy1s1jyrzq6tkfpy6d4jay__image.png`

### 2026-03-13 10:45:26 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Ну вы в препроде заполните, я продолжу опыты с чтением. Вдруг поможет? Тогда и в прод накатим.

### 2026-03-13 10:46:09 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

хорошо, край пн на препроде

### 2026-03-13 10:50:34 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

если пока не нужна завязка на edp_event_id=key то могу ща накатить

### 2026-03-13 10:51:18 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Накати, пожалуйста, никаких завязок не нужно. Просто новый uuid

### 2026-03-13 10:52:03 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

У нас в соседнем топике была проблема с этим id - коллеги туда бинарник влепили, Kafka REST Proxy отдавал данные только в binary )

### 2026-03-13 10:52:16 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

null - тоже нехорошо. Наверное )

### 2026-03-13 10:52:38 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Напиши, когда применишь, я форс сделаю в какой-нибудь топик, проверю.

### 2026-03-13 11:01:57 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

отправил деплой

### 2026-03-13 11:02:08 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

через минут 10 можно поверять

### 2026-03-13 11:14:49 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

блок очереди на смс   "event_id" : "f442acce-1115-4df9-bdec-f5ab4043c9fb",

### 2026-03-13 11:15:04 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

организацию не находит с       "edp_id" : "1f89151b-5ff6-4015-a6c2-58735342deb9",

### 2026-03-13 11:19:59 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

могу в бд создать орг с 1f89151b-5ff6-4015-a6c2-58735342deb9

### 2026-03-13 11:32:17 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Мурад, можешь глянуть на препроде reference? я сейчас инициировал одно сообщение, что-то ушло в outgoing, теперь топик сломался )) пишет: {"error_code":40801,"message":"com.fasterxml.jackson.core.JsonParseException: Unrecognized token 'a215198e': was expecting (JSON String, Number, Array, Object or token 'null', 'true' or 'false')\n at [Source: REDACTED (`StreamReadFeature.INCLUDE_SOURCE_IN_LOCATION` disabled); line: 1, column: 10]"}

### 2026-03-13 11:32:24 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Похоже id некорректный?

### 2026-03-13 12:02:48 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

какой id события?

### 2026-03-13 12:03:12 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

а там одно

### 2026-03-13 12:03:40 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Да, там одно

### 2026-03-13 12:03:53 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

{
  "source" : "hhhrm_31_karasev",
  "body" : {
    "grade" : null,
    "band" : null,
    "compensation_component_type" : null,
    "management_category" : null,
    "position_level" : [
      {
        "code" : "000000007",
        "name" : "Expert",
        "id_1c" : "37827ee8-e37b-11e9-9185-005056966bbe",
        "edp_id" : "60129837-7283-431c-a36c-12dec9e0efe1",
        "is_delete" : false,
        "event_type" : "UPDATE"
      }
    ],
    "position_role" : null,
    "territory" : null,
    "bonus_type" : null,
    "positions" : null
  },
  "event_timestamp" : "2026-03-13T14:26:40.54668",
  "event_id" : "642146c6-5b0b-4aed-b219-30420c28a07f",
  "event_type" : "UPDATE",
  "source_offset_1c" : 2208,
  "edp_event_id" : "b7632204-3676-4e1b-9883-a4b7ec135159"
}

### 2026-03-13 12:04:20 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

а в качестве id что закинул?

### 2026-03-13 12:04:48 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

a215198e-bb5d-416e-8e63-96b5b014da8c

### 2026-03-13 12:05:08 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Ага, вот на него и ругается {"error_code":40801,"message":"com.fasterxml.jackson.core.JsonParseException: Unrecognized token 'a215198e': was expecting (JSON String, Number, Array, Object or token 'null', 'true' or 'false')\n at [Source: REDACTED (`StreamReadFeature.INCLUDE_SOURCE_IN_LOCATION` disabled); line: 1, column: 10]"}

### 2026-03-13 12:05:25 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Ладно, убери, пожалуйста, видимо не помогает.

### 2026-03-13 12:05:38 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Мы сейчас зачистим очередь.

### 2026-03-13 12:06:03 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Или там в кавычках ID должен был быть.

### 2026-03-13 12:06:14 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

так ты ключ пыатешься как что-то другое десерилизавать, а нужен UUID

### 2026-03-13 12:06:40 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Это не я, это рест прокси (

### 2026-03-13 12:07:58 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

вернее ключ  - это строка, рест прокси должен норм строку обрабатывать. Может Антон доработает чтоб нормально обрабатывался этот ключ?

### 2026-03-13 12:08:10 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Верни пока null, я пока с Антоном разные гипотезы юзаю.

### 2026-03-13 12:08:17 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

С ним сложно.

### 2026-03-13 12:08:20 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

ок

### 2026-03-13 12:08:37 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Напиши, когда готово, пожалуйста, я много сообщений закину.

### 2026-03-13 12:09:40 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Решили пересоздать топик пока ждем от тебя возврата null ))

### 2026-03-13 12:10:42 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

ок

### 2026-03-13 12:15:35 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

запустил

### 2026-03-13 12:15:51 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

задеплоил

### 2026-03-13 12:15:57 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Спасибо, Мурад! Надеюсь победим кафку сегодня

### 2026-03-16 11:40:04 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Мурад, слушай. База обновлялась. Я тебя обманул. Нас же перетащили на новый сервак разработки и базы с прода вытащили....

### 2026-03-16 11:40:25 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Сейчас постараюсь выбирать employee со старыми edp_id...

### 2026-03-16 12:17:43 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Мурад, я закинул 1575 новых сообщений в incoming_employee. В outgoing пока ничего не вижу... Проверь, пожалуйста.

### 2026-03-16 12:18:20 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

в эмплои заблочилась очередь, в structure тоже

### 2026-03-16 12:18:37 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Если опять заблочилось, дай мне edp_id проверю. Но я выбирал все employee, которые до 01.02.2026 фигурировали. То есть у тебя на стенде они должны быть

### 2026-03-16 12:18:58 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

structure я не трогал.

### 2026-03-16 12:19:17 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

Антон может дропнуть очередь? а то там вручную долго будем сейчас определять

### 2026-03-16 12:19:40 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

лучше все топики дропнуть

### 2026-03-16 12:19:40 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

С Антоном сложнее всех. Вряд ли.

### 2026-03-16 12:20:19 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Получается, что в тех 200-стах которые я ранее кинул, были проблемы, ты расчистил только 27?

### 2026-03-16 12:20:32 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

ага

### 2026-03-16 12:21:32 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Как быть?

### 2026-03-16 12:22:27 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

запросил доступ на прерод, чтобы мог скипать сообщения. Пока как вариант чтоб Антон заного дропнул

### 2026-03-16 12:23:44 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Individual не заблочена?

### 2026-03-16 12:25:08 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

ага, там только одно сообщение было

### 2026-03-16 12:25:28 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Ок, тогда тестирую в reference и individual.

### 2026-03-16 13:59:55 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Мурад, вроде почистили incoming_employee, я туда налил сообщений. Можешь пнуть outgoing_employee?

### 2026-03-16 14:03:01 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

только через деплой могу попробовать рестартануть ща

### 2026-03-16 14:03:06 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

отправил деплой

### 2026-03-16 14:05:12 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Пока оффсеты не поменялись в аутгоин: {"beginning_offset":12645,"end_offset":12675}

### 2026-03-16 14:12:07 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

ага, мне никак не дадут доступ

### 2026-03-16 14:14:08 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

ну тогда индивидуал запускаю в бесконечное чтение

### 2026-03-16 14:15:46 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

сейчас перезапустим, сек

### 2026-03-16 14:16:11 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

structure бы тоже зачистить

### 2026-03-16 14:19:21 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

их в конец все закинут ок, заного закинешь?

### 2026-03-16 14:19:34 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

мне сложно объяснить админу ща будет

### 2026-03-16 14:19:38 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

ну давай

### 2026-03-16 14:19:49 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

позже дадут доступ

### 2026-03-16 14:20:16 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

это только employee же? а то я индивидуалов сейачс лью около 1000+

### 2026-03-16 14:21:32 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

все прогнали

### 2026-03-16 14:22:38 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

employee и structure

### 2026-03-16 14:23:35 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

запустил сериализацию эмплойи

### 2026-03-16 14:41:19 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Странно, но эмплойи не сменили офсеты в аутгоин {"beginning_offset":12645,"end_offset":12675}

### 2026-03-16 14:42:59 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

туда больше не послупало событий, это 30 скипнули

### 2026-03-16 14:43:33 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

сорян, не запустил продюс

### 2026-03-16 14:49:57 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Маловато прибавилось: {"beginning_offset":12645,"end_offset":12712}
Я подливал около 1000

### 2026-03-16 14:50:00 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

или больше

### 2026-03-16 14:52:12 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

ну сейчас еще накидаю

### 2026-03-16 14:56:39 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

скорее всего что-то снова лишнее ушло, очередь блокнулась

### 2026-03-16 14:57:04 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

ну ладно, часа через два теперь смогу только рестартнуть публикацию

### 2026-03-16 14:57:25 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

пока как вариант на других топиках потестить

### 2026-03-16 14:57:35 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Знать бы что лишнее - я отбор поставил не ранее 1 февраля edp_id должны быть

### 2026-03-16 14:58:10 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

а на других топиках старнно все работает. Только референс вычитывается, но там всего 2000 сообщений маленьких

### 2026-03-16 14:58:50 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

походу прокси из-за размера отсекает

### 2026-03-16 16:09:32 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Там какой-то нестабильный бардак. Каждый раз разное поведение.

### 2026-03-17 11:37:51 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Мурад, получается employee мы не сможем протестировать для Кафки? Не стало понятно, почему вчера очередь останавливалась? Опять некорректные edp_id? Ждем перезалив?

### 2026-03-17 11:48:27 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

Привет, ага блок очереди скорее всего связан с некорректными данными

### 2026-03-17 11:48:50 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

ошибки чтения других топиков - уже рестпрокси

### 2026-03-17 11:59:58 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

Мурад, давай по structure здесь, чтобы не флудить в статус треде

### 2026-03-17 12:00:12 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

проверяю, куда отправлял

### 2026-03-17 12:00:21 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

пусть там лучше, нужен Антон кажется

### 2026-03-17 12:01:18 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

в общем лучше там, так как сразу будем тэгать Антона. Пока выглядит, что рест прокси не заработал норм

### 2026-03-17 12:01:25 UTC — user `xpd4nj7b33ye9xouiinge5nrua`

ок

### 2026-03-17 12:05:29 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

в общем сразу тэгай Атнона, рест прокси в его руках, только он сможет починить))

### 2026-03-20 14:23:39 UTC — user `typ5k1deej8xdmnyqapxr4qbgy`

Файлик по сверке начислений тут https://onetime.hh.ru/getmsg?token=hvs.stlsACsAro53c7jHATKsHMjK&filetoken=hvs.Yvif4HlALhSRqbaLyCc22iam&filename=%D0%A1%D0%B2%D0%B5%D1%80%D0%BA%D0%B0%20%D0%BD%D0%B0%D1%87%D0%B8%D1%81%D0%BB%D0%B5%D0%BD%D0%B8%D0%B9%20EDP%20%D0%B8%20%D0%97%D0%A3%D0%9F%202026-03-19.xlsx
