# Продюсерское окружение Канье Уэста: изменения сети музыкального сотрудничества

## Исследовательский вопрос

Как менялся круг продюсеров музыки Kanye West / Ye на протяжении карьеры? Кто оставался постоянным участником, кто появлялся только в отдельные периоды и насколько менялся состав команды?

## Коротко о результатах

Все выводы относятся к задокументированным кредитам на релизах, где Канье единственный основной исполнитель.

- В данных найдено **144 продюсера** помимо самого Канье (возможны дубли, см. [проверку качества](#проверка-качества)).
- **123 из 144** встречаются только в одном из четырех периодов. В нескольких периодах участвуют 14,6%.
- Самый устойчивый участник — **Mike Dean**: 51 трек, присутствует во всех четырех периодах.
- Составы соседних альбомов пересекаются слабо: средний коэффициент Жаккара **0,08**.
- Среднее число продюсеров на трек (среди треков с такими кредитами) выросло с **1,4** до 2009 года до **3,4-3,7** после 2010 года.

## Новизна и похожие проекты

Поиск проводился 25 декабря 2026 года через веб-поиск по запросам:

- `Kanye West producers dataset Kaggle`
- `GitHub producer collaboration network MusicBrainz hip-hop dataset Kanye`

Найденные близкие материалы:

| Материал | Что содержит |
|---|---|
| [huggingartists/kanye-west](https://huggingface.co/datasets/huggingartists/kanye-west) | Тексты песен |
| [Kanye West production discography](https://en.wikipedia.org/wiki/Kanye_West_production_discography) | Песни, которые продюсировал сам Уэст |
| [MusicBrainz на Netzschleuder](https://networks.skewed.de/net/musicbrainz) | Сеть связей всей базы MusicBrainz |
| [Gienapp et al., DHQ 15.1](https://dhq-static.digitalhumanities.org/pdf/000504.pdf) | Сети сотрудничества в джазе и хип-хопе по Discogs |

По этим запросам готовый датасет с продюсерскими кредитами по трекам всей карьеры Канье Уэста не найден. Это не доказывает, что такого набора не существует.

## Корпус

**Единица наблюдения:** одна музыкальная запись с отдельным MusicBrainz recording ID.

**Включено:**

- треки официальных (по статусу MusicBrainz) альбомов и EP, где Ye единственный основной исполнитель;
- треки его синглов, если они не помечены как повторы альбомных записей.

**Не включено:**

- совместные и групповые проекты (*Watch the Throne*, *KIDS SEE GHOSTS*, *Vultures* и другие);
- релизы, где Ye только приглашенный исполнитель или продюсер;
- сборники, live-релизы, ремиксы и другие вторичные типы;
- альтернативные версии, видео и возможные дубликаты.

**Объем:**

| Показатель | Значение |
|---|---|
| Загружено изданий | 390 |
| Появлений треков на изданиях | 3181 |
| Уникальных записей | 738 |
| **Из них в основном корпусе** | **260** |
| Нерешенные совместные и групповые проекты | 211 |
| Альтернативные версии | 185 |
| Возможные дубликаты | 56 |
| Видео | 26 |

Из 260 треков 192 относятся к 11 альбомам, 37 к семи EP и 31 к синглам.

## Источники и условия использования

| Источник | Роль в проекте |
|---|---|
| [MusicBrainz API](https://musicbrainz.org/doc/MusicBrainz_API) | Релизы, треки, продюсерские кредиты, семплы |
| [Discogs API](https://www.discogs.com/developers) | Дополнительные продюсерские кредиты по трекам |
| [Wikidata Query Service](https://query.wikidata.org/) | Сопоставление ID MusicBrainz (P434) и Discogs (P1953) |
| Официальные кредиты | Ручная проверка |

Токен Discogs и папка `data/cache` с исходными ответами API в репозиторий не выкладываются.

## Методология

1. **Связанные артисты.** По связям Канье в MusicBrainz определяются группы и коллективы, релизы которых нужно проверить.
2. **Релизы.** Все страницы browse-запросов по release groups и официальным изданиям (1996-2026).
3. **Треки.** Для каждого издания загружается полный трек-лист. Записи объединяются только по recording MBID. Похожие названия помечаются, но не объединяются.
4. **Кредиты MusicBrainz.** Берутся только связи типа `producer`. Роли producer, co-producer, additional production, executive, associate и assistant различаются. Кредиты уровня release не переносятся на треки.
5. **Семплы.** Связи `samples material` и `samples from artist`. Если связи нет, ставится `not_documented`.
6. **Wikidata.** Найдены элементы для 117 из 176 MusicBrainz ID продюсеров.
7. **Discogs.** Издания берутся по ссылкам из MusicBrainz (130 ссылок). Добавлено 573 строки кредитов. 123 кредита не сопоставлены с треком однозначно и не добавлены.
8. **Анализ.** Учитываются producer, co-producer и additional production. Сам Ye исключен.

Сопоставление людей из Discogs:

| Способ | Строк кредитов |
|---|---|
| Идентификаторы Wikidata | 309 |
| Сам Ye | 154 |
| Точное совпадение имени | 63 |
| Только Discogs ID | 47 |

Запросы к MusicBrainz делаются не чаще одного в секунду с указанием User-Agent. Ответы кэшируются.

## Описание датасета

Файл: `data/processed/dataset.csv`, 260 строк.

| Поле | Описание |
|---|---|
| `track_title` | Название трека |
| `artist` | Исполнитель |
| `album` | Альбом, EP или сингл |
| `year` | Самый ранний год среди загруженных изданий записи |
| `release_type` | `Album`, `EP` или `Single` |
| `recording_mbid` | ID записи в MusicBrainz |
| `producers` | Продюсеры через `;` |
| `co_producers` | Сопродюсеры через `;` |
| `additional_production` | Дополнительное продюсирование через `;` |
| `producer_source_urls` | Ссылки на источники кредитов (содержат ID исходных записей) |
| `data_sources` | `musicbrainz` или `discogs;musicbrainz`. MusicBrainz указан всегда, так как из него взята сама запись |
| `sampling_status` | `yes` или `not_documented` |
| `sampled_tracks` | Названия исходных композиций |
| `sampled_artists` | Их исполнители |
| `sampling_source_urls` | Ссылки на информацию о семплах |

**Пропуски** обозначаются пустой строкой и означают «не задокументировано», а не «отсутствует».

## Результаты

### Покрытие данными

| Часть корпуса | Треков | С продюсерским кредитом |
|---|---|---|
| Альбомы | 192 | 172 (89,6%) |
| EP | 37 | 1 (2,7%) |
| Синглы | 31 | 6 (19,4%) |
| **Всего** | **260** | **179 (68,8%)** |

Если не считать кредиты самого Ye, продюсеры указаны у **49,6%** треков.

Добавление Discogs увеличило число записей с кредитами с 216 до 258 (считая основной корпус и нерешенные проекты).

### Влияние второго источника

**Сравнение источников**

<img width="989" height="690" alt="image" src="https://github.com/user-attachments/assets/66caaf8c-cc45-4b74-9351-9a308cf0f348" />

**Что измеряет:** число продюсеров на альбоме только по MusicBrainz и по двум источникам. Заметнее всего добавление Discogs на *BULLY* (с 9 до 13) и *Graduation* (с 10 до 13). На *Donda*, *Jesus Is King* и *ye* число не изменилось.

**Ограничение:** рост может отражать как заполнение пробелов, так и несопоставленные дубли людей.

### Продюсеры по годам и альбомам

**Продюсеры по годам**

<img width="1189" height="390" alt="image" src="https://github.com/user-attachments/assets/a8a856b7-e483-4310-b25d-4c36aef260f5" />


**Продюсеры по альбомам и покрытие**

<img width="989" height="590" alt="image" src="https://github.com/user-attachments/assets/4b332424-030b-41a6-ab6e-eaacaeeefd81" />

<img width="989" height="790" alt="image" src="https://github.com/user-attachments/assets/7ee55747-13e6-4df1-98ba-fd9cef29cca8" />


| Альбом | Продюсеров | Вернувшиеся | Новые |
|---|---|---|---|
| The College Dropout | 4 | 0 | 4 |
| Late Registration | 4 | 0 | 4 |
| Graduation | 13 | 4 | 9 |
| 808s & Heartbreak | 5 | 1 | 4 |
| My Beautiful Dark Twisted Fantasy | 14 | 6 | 8 |
| Yeezus | 26 | 3 | 23 |
| The Life of Pablo | 37 | 7 | 30 |
| ye | 8 | 2 | 6 |
| Jesus Is King | 17 | 4 | 13 |
| Donda | 39 | 11 | 28 |
| BULLY | 13 | 0 | 13 |

**Что измеряет:** число разных людей с кредитами. «Вернувшиеся» уже встречались на одном из более ранних релизов корпуса.

**Ограничение:** на число влияют длина альбома и полнота кредитов.

### Смена состава

**Вернувшиеся и новые**

<img width="989" height="590" alt="image" src="https://github.com/user-attachments/assets/bc2e6197-a56d-4453-bee6-6e66403f7395" />

**Сходство соседних альбомов**

<img width="989" height="590" alt="image" src="https://github.com/user-attachments/assets/e7c87a70-8a5f-4469-a0b8-9bbcf001cabf" />

**Что измеряет:** коэффициент Жаккара равен доле общих участников среди всех участников двух соседних альбомов: 0 означает отсутствие общих, 1 означает одинаковый состав. Среднее значение 0,08, наибольшее (около 0,27) у *My Beautiful Dark Twisted Fantasy*.

**Ограничение:** один пропущенный кредит заметно меняет коэффициент маленькой команды.

### Постоянные и временные участники

Чаще всего встречаются (число треков): Mike Dean (51), Ojivolta (20), Boogz (17), Noah Goldstein (17), Jeff Bhasker (12), Jon Brion (12), No I.D. (8), Patrick Reynolds (8).

**Продюсеры по периодам**

<img width="780" height="590" alt="image" src="https://github.com/user-attachments/assets/8afadfc3-53e6-4a7e-a800-e49db7184eef" />

- **Во всех четырех периодах:** Mike Dean.
- **Преимущественно в раннем периоде:** Jon Brion (только до 2009 года).
- **Преимущественно в позднем периоде:** Ojivolta (только с 2021 года).
- **Как минимум в трех периодах** по данным кода: Mike Dean, Jeff Bhasker, Patrick Reynolds, Plain Pat, Warryn Campbell. Patrick Reynolds и Plain Pat, вероятно, один человек: это нужно проверить.

**Ограничение:** границы периодов (до 2009, 2010–2015, 2016–2020, с 2021) выбраны исследователем.

### Сеть сотрудничества

**Сеть продюсеров**

<img width="1289" height="989" alt="image" src="https://github.com/user-attachments/assets/d4276da5-d6c2-495f-b64f-84b0ffc9466e" />

**Что измеряет:** ребро соединяет двух продюсеров с кредитами на одной записи. Показаны 30 самых связанных участников. В центре сети находятся Mike Dean и Noah Goldstein.

**Ограничение:** общий кредит не доказывает, что люди работали вместе лично.

### Продюсеры на трек

**Продюсеры на трек**

<img width="989" height="390" alt="image" src="https://github.com/user-attachments/assets/dab769fc-4f83-4193-a2fa-0b7d8c0411eb" />

| Период | Треков с кредитами | Среднее число продюсеров |
|---|---|---|
| До 2009 | 33 | 1,42 |
| 2010–2015 | 22 | 3,73 |
| 2016–2020 | 38 | 3,73 |
| С 2021 | 36 | 3,44 |

**Что измеряет:** среднее по трекам, где есть хотя бы один продюсер помимо Ye.

**Ограничение:** треки без таких кредитов не входят; неполные кредиты занижают значение.

### Семплирование

**Семплирование по периодам**

<img width="790" height="390" alt="image" src="https://github.com/user-attachments/assets/2d8f37cd-8d6b-4ca3-85fa-6ecfe497e00d" />

| Период | Треков | С задокументированным семплом |
|---|---|---|
| До 2009 | 120 | 42 (35,0%) |
| 2010–2015 | 26 | 15 (57,7%) |
| 2016–2020 | 44 | 14 (31,8%) |
| С 2021 | 70 | 8 (11,4%) |

**Что измеряет:** долю треков, для которых в MusicBrainz есть связь о семпле.

**Ограничение:** это частота документирования, а не реального использования семплов. Низкая доля в позднем периоде может объясняться неполнотой базы.

## Проверка качества

| Проверка | Результат |
|---|---|
| Дубликаты recording ID | 0 |
| Некорректные ID записей | 0 |
| Некорректные ID продюсеров | 0 |
| Строки кредитов без MusicBrainz ID (только Discogs) | 47 |
| Треки без года | 0 |
| Треки без продюсерских кредитов | 81 |
| Пары «трек и продюсер» с разными ролями | 78 |
| Одно имя с разными ID | 1 |
| Ошибки загрузки | 1 (издание Discogs, ошибка 404) |

Разные роли у одной пары возможны из-за расхождения источников. В таком случае человек может оказаться сразу в нескольких колонках ролей.

## Ручная проверка

Из основного корпуса случайно выбраны треки (`random_state=42`, выборка выводится в ноутбуке на этапе 7). Они сверяются с официальными кредитами.

| № | Трек | Альбом | Продюсеры в датасете | Продюсеры в официальном источнике | Ссылка на источник | Совпадение (yes / partial / no) |
|---|---|---|---|---|---|---|
| 1 | Wack Niggaz (Bonus Beats) | Unreleased Joints Volume 5 (2004) | не указаны | Kanye West | https://genius.com/Kanye-west-wack-niggas-demo-lyrics | no |
| 2 | Everything We Need | Jesus Is King (2019) | producer: Finatik N Zac, Ronny J, Ye | Kanye West, Federico Vindver, BoogzDaBeast, RONNY J, MIKE DEAN & Jess Jackson | https://genius.com/Kanye-west-everything-we-need-lyrics | partial |
| 3 | Never Abandon Your Family | Life of the Party (2022) | не указаны | Kanye West & Ojivolta | https://genius.com/Kanye-west-never-abandon-your-family-lyrics | no |
| 4 | Jesus Is Lord | Jesus Is King (2019) | producer: Angel Lopez, Brian “All Day” Miller, Federico Vindver, Timbaland, Ye | Kanye West, Timbaland, Brian Miller, Federico Vindver & BabeTruth | https://genius.com/Kanye-west-jesus-is-lord-lyrics | partial |
| 5 | New Again | Donda (2021) | 88‐Keys;Boogz;Dem Jointz;Mia Wallis;Ojivolta;Wallis Lane | Kanye West, Dem Jointz, 88-Keys, Ojivolta, BoogzDaBeast, Wallis Lane & Mia Wallis | https://genius.com/Kanye-west-new-again-lyrics | yes |
| 6 | GEMINI SEASON | GEMINI SEASON (2026) | не указаны | Kanye West | https://genius.com/Kanye-west-gemini-season-lyrics | no |
| 7 | Ghost Town | ye (2018) | producer: Ye; co-producer: Mike Dean; additional: Francis and the Lights, benny blanco | Kanye West, MIKE DEAN, benny blanco, Francis and the Lights & Noah Goldstein | https://genius.com/Kanye-west-ghost-town-lyrics | partial |
| 8 | New Slaves | Yeezus (2013) | producer: Ye; co-producer: Benjamin Bronfman, Teachers; additional: Ché Pope; Mike Dean; Noah Goldstein; SAK PASE | Kanye West, Ben Bronfman, MIKE DEAN, Travis Scott, Noah Goldstein, SAK PASE & Che Pope | https://genius.com/Kanye-west-new-slaves-lyrics | partial |
| 9 | Intro | The College Dropout (2004) | не указаны | Kanye West | https://genius.com/Kanye-west-intro-annotated | no |
| 10 | Wouldn’t Leave | ye (2018) | producer: Ye; additional: Mike Dean | Kanye West, Justin Vernon, MIKE DEAN, Noah Goldstein, Phil Cook (Producer) & Ty Dolla $ign | https://genius.com/Kanye-west-wouldnt-leave-lyrics | partial |

**Итог:** проверено 10 треков; полных совпадений 1, частичных 5, расхождений 4.

**Что обнаружено:** Все места с расхождениями - в MusicBrainz не указан продюсер, а в официальном источнике он один - Канье Уэст, а частичные совпадения обычно затрагивают случаи, когда в MusicBrainz указано меньше продюсеров, чем в действительности, что скорее всего снова говорит об ограниченности MusicBrainz, так как все поля заполняются редактарами-волонтерами

## Ограничения

- **Неполнота источников.** MusicBrainz и Discogs заполняются пользователями и неравномерно.
- **Спорный состав корпуса.** В него вошли EP вроде *Unreleased Joints* и *Glow in the Dark*, которые имеют статус official в MusicBrainz, но их официальность не подтверждена. Они снижают покрытие кредитами.
- **Без совместных проектов.** Выводы не описывают всю карьеру: важная часть сотрудничества осталась за пределами корпуса.
- **Версии и даты.** Разные версии одной песни могут распознаваться неточно; год зависит от дат, указанных у изданий.
- **Дубли людей.** Сопоставление по имени и разные ID могут объединять разных людей или разделять одного.
- **Неодинаковый размер периодов.** Число треков по периодам различается от 26 до 120.
- **Интерпретация.** Кредит не показывает величину вклада и характер взаимодействия.

## Структура проекта и запуск

```
project.ipynb               код и описание этапов
README.md                   описание проекта
AI_LOG.md                   журнал использования ИИ
requirements.txt            зависимости
data/processed/dataset.csv  итоговый датасет
figures/                    графики
```

Запуск:

1. Установить зависимости: `pip install -r requirements.txt`.
2. Создать в папке проекта файл `discogs.token` с персональным токеном Discogs.
3. Выполнить `project.ipynb` сверху вниз.

Базы данных постоянно обновляются, поэтому при сборе без сохраненного кэша результаты могут отличаться.
