$$ \begin{array}{c} \Large \color{#e2b041}\mathbf{Lampadion} \\
\text{ } \\
\normalsize \mathbf{Расширенный \ ввод \ символов \ Юникода \ для \ разных
\ языков \ и\ задач} \\
\small \text{Кроссплатформенный слой между вашей клавиатурой и обширной
библиотекой символов} \\
\text{ } \\
\small \text{Ænglisċ sprǣċ | Français | Română | Tiếng Việt | Hànyǔ Pīnyīn … } \\
\small \text{Ελληνική γλώσσα | 𐐔𐐯𐑅𐐨𐑉𐐯𐐻 𐐈𐑊𐑁𐐰𐐺𐐯𐐻 | ᚹᛟᛞᛁᚾᛊ᛫ᚱᚢᚾᛟ … } \\
\small \text{Словѣньскъ ѩꙁыкъ | Қазақ тілі | Рꙋмѫнѣскъ | Аԥсуа бызшәа … } \\
\end{array}
$$

<p align="center">
	<img src="https://img.shields.io/badge/Rust-b7410e?logo=rust" alt="Rust"/>
	<img src="https://img.shields.io/badge/Unicode-5455fe?logo=unicode&logoColor=white" alt="Unicode"/>
	<img src="https://img.shields.io/badge/文_Fluent_Project-grey" alt="Localization: Project Fluent"/>
	<img src="https://img.shields.io/badge/©_MPL--2.0-lightgrey" alt="License MPL-2.0"/>
	<img src="https://img.shields.io/badge/Windows-0078D4?logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0wIDMuNWw5LjktMS40djkuNUgwVjMuNXptMTEuMS0xLjZMMjQgMHYxMS42SDExLjFWMS45ek0wIDEyLjloOS45djkuNUwwIDIxdi04LjF6bTExLjEgMEgyNHYxMS4xTDExLjEgMjIuMlYxMi45eiIvPjwvc3ZnPg==" alt="Windows"/>
	<img src="https://img.shields.io/badge/Linux-F4BC00?logo=linux&logoColor=grey" alt="Linux"/>
	<!-- <img src="https://img.shields.io/badge/Android-9fc137?logo=android&logoColor=white" alt="Android"/> -->
	<!-- <img src="https://img.shields.io/badge/iOS-5fc9f8?logo=apple&logoColor=white" alt="iOS"/> -->
	<!-- <img src="https://img.shields.io/badge/macOS-5fc9f8?logo=apple&logoColor=white" alt="macOS"/> -->
</p>

<p align="center">
🜁🜃🜂🜄🝞🝟🜲🜅🜆🜊🜍🝁🝆🝗🝘🜬🝩⚶⚴☊♉︎☄︎⚲⛤☤⚚☥♕♔♥♣⅍℆⌬⮃⬱⇶‽⁗⅝≋∰∜ …<br>☰☱☲☳☯︎☴☵☶☷
</p>

---

> [!WARNING]
> Проект «Лампадион» в настоящее время находится на ранних стадиях разработки.\
> Это преемник проекта
> [DSL KeyPad](https://github.com/Archivum-Marmoreum/DSL-KeyPad).

**Лампадион** — кроссплатформенное приложение для расширения возможностей
пользовательского ввода. Оно открывает доступ к тысячам символов Юникода прямо с
клавиатуры: латиница, кириллица, эллиница, редкие или исторические письменности,
а также специальные, типографские, математические, алхимические и другие
тематические знаки становятся естественной частью обычного набора и всегда
остаются под рукой прямо во время работы с текстом.

Вам больше не нужно искать нужный знак в сторонних картах символов, на
интернет-ресурсах или в альтернативных раскладках — всё вводится встроенными
механизмами приложения. С Лампадионом можно писать на множестве языков мира,
переключаясь только между русской и английской раскладками: французский,
немецкий, чешский, вьетнамский или древнеанглийский свободно набираются поверх
стандартной English US.

## Механизмы ввода

Лампадион оперирует несколькими концепциями работы с вводом в рамках одной
системы:

- **Клавиатурные привязки** — непосредственная привязка символов и
  последовательностей к клавиатурным сочетаниям.\
  <kbd>Правый Alt</kbd> <kbd>+</kbd> <kbd>Клавиша «A»</kbd> <kbd>→</kbd>
  <kbd>Символ «Ă»</kbd>
- **Композиция** — последовательный ввод символов посредством специальных
  композиционных последовательностей.\
  <kbd>Текст «AE»</kbd> <kbd>→</kbd> <kbd>Символ «Æ»</kbd>,
  <kbd>Текст «TH»</kbd> <kbd>→</kbd> <kbd>Символ «Þ»</kbd>,
  <kbd>Текст «ІѦ»</kbd> <kbd>→</kbd> <kbd>Символ «Ѩ»</kbd>
- **IME** — специализированные системы ввода, реализующие языковые и письменные
  методы набора текста.\
  <kbd>Контекстный ввод «tieesng Vieejt»</kbd> <kbd>→</kbd> <kbd>Контекстный
  результат «tiếng Việt»</kbd>
- **Расширение текста** — автоматическая подстановка текста и динамически
  формируемых значений по заданным сокращениям.\
  <kbd>Текст «:‍date‍:»</kbd> <kbd>→</kbd> <kbd>Текущая дата «DD/MM/YYYY»</kbd>

Отдельно стоит упомянуть **поиск** — механизм быстрого доступа к каталогу.
Достаточно вызвать его комбинацией клавиш и ввести полное или частичное
название, чтобы сразу отобрать нужный вариант
и отправить его в поле ввода — без переключения на браузер, сторонние таблицы
символов или ручной процесс копирования-вставка.

<kbd>Запрос «Руна Альгиз»<br/>Запрос «Руна Эолх»</kbd> <kbd>→</kbd>
<kbd>Результат «ᛉ»</kbd>, <kbd>Запрос «Алхим Ртуть»<br/>Запрос «Астро
Меркурий»</kbd> <kbd>→</kbd> <kbd>Результат «☿»</kbd>

## Курируемая библиотека

<p align="center">
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/Ẳ-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/𝔄-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/🅰-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/Ǽ-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/Œ-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/Ŋ-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/Ⱙ-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/Ꙃ-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/Ꚗ-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/ᛉ-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/𐰌-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/𐠎-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/𐎯-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/𐫚-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/🉡-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/☴-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/ꆛ-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/🜍-grey" />
<img alt="Static Badge" style="height: 32px;width: 32px;" src="https://img.shields.io/badge/♅-grey" />
</p>

Главный компонент Лампадиона — его собственная библиотека символов. Она не
заменяет полную карту Юникода, а сосуществует с ней, добавляя авторские
метаданные, локализованные названия, теги, связи и расширенные возможности для
отобранного перечня символов.

Именно курируемая библиотека определяет, как такой символ представлен в системе
и как он интегрируется со всеми встроенными механизмами ввода.

Курируемая библиотека охватывает тысячи символов. К ранее упомянутым категориям
добавляются черты И цзин и Тайсюань цзин, астрономические, геомантические и
валютные знаки, игральные карты, масти и многое другое.

Среди систем письма можно отметить германские руны, глаголицу, парфянское,
самаритянское, пальмирское, карийское, древнетюркское, согдийское и
древнесогдийское письмо, а также письменность носу — и этим перечень не
ограничивается.

## Сообществоа

- [Нормы поведения](https://github.com/Lampadion/.github/blob/main/CODE_OF_CONDUCT.md)
- [Условия использования](https://github.com/Lampadion/.github/blob/main/TERMS_OF_USE.md)
- [Вклад](https://github.com/Lampadion/Core/blob/main/CONTRIBUTING.md)
- [Безопасность](https://github.com/Lampadion/Core/blob/main/SECURITY.md)
- [Поддержка](https://github.com/Lampadion/Core/blob/main/SUPPORT.md)

## Организация

Лампадион — это самостоятельная проектная организация, входящая в состав
организации [@NKARDAZ](https://github.com/NKARDAZ), которая представляет её
создательницу и служит центральной организацией для проектов создательницы.

Организация поддерживает собственные репозитории, рабочие процессы разработки и
структуру управления проектами.

### Управление проектом

Лампадион использует двухуровневую структуру управления проектом:

- **Управление на уровне портфеля:**
  [Lampadion — Project Overview](https://github.com/NKARDAZ/.github/issues/1)
  отслеживает общее состояние проекта, стратегические приоритеты, текущие
  направления работы и ключевые этапы развития.
- **Управление на уровне проекта:**
  Специализированные
  [GitHub Projects](https://github.com/orgs/Lampadion/projects) и репозитории
  Лампадиона предназначены для управления задачами разработки, функциональными
  возможностями, исследованиями, проблемами и этапами реализации.

Запись на уровне портфеля предоставляет общее представление о проекте, не
дублируя при этом его непосредственный бэклог разработки.
