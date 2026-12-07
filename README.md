# Практичні та лабораторні роботи з Web-програмування

> **Студент:** Цвик Віктор  
> **Група:** КН-310  
> **Навчальний заклад:** ВСП «Фаховий коледж інформаційних технологій НУ "Львівська політехніка"»  
> **Дисципліна:** Web-програмування (3-й курс, 2026)  
> **Live Demo (GitHub Pages):** [https://joshbuysell.github.io/it_college_web/](https://joshbuysell.github.io/it_college_web/)  
> **Лабораторна робота №3:** [https://joshbuysell.github.io/it_college_web/lab3/](https://joshbuysell.github.io/it_college_web/lab3/)  
> **Лабораторна робота №4:** [https://joshbuysell.github.io/it_college_web/lab4/](https://joshbuysell.github.io/it_college_web/lab4/)  
> **Лабораторна робота №5:** [https://joshbuysell.github.io/it_college_web/lab5/](https://joshbuysell.github.io/it_college_web/lab5/)  
> **Лабораторна робота №6:** [https://joshbuysell.github.io/it_college_web/lab6/](https://joshbuysell.github.io/it_college_web/lab6/)  
> **Лабораторна робота №7:** [https://joshbuysell.github.io/it_college_web/lab7/](https://joshbuysell.github.io/it_college_web/lab7/)  
> **Лабораторна робота №8:** [https://joshbuysell.github.io/it_college_web/lab8/](https://joshbuysell.github.io/it_college_web/lab8/)  
> **Лабораторна робота №9:** [https://joshbuysell.github.io/it_college_web/lab9/dist/lab9/browser/](https://joshbuysell.github.io/it_college_web/lab9/dist/lab9/browser/)  
> **Лабораторна робота №10 (Клієнт):** [https://joshbuysell.github.io/it_college_web/lab10/](https://joshbuysell.github.io/it_college_web/lab10/)  
> **Лабораторна робота №10 (Live Render API):** [https://it-college-lab10.onrender.com/api/v1/todoItem](https://it-college-lab10.onrender.com/api/v1/todoItem)  
> **Лабораторна робота №11 (Клієнт):** [https://joshbuysell.github.io/it_college_web/lab11/](https://joshbuysell.github.io/it_college_web/lab11/)  
> **Лабораторна робота №11 (Swagger UI на Render):** [https://it-college-lab11.onrender.com/api-docs](https://it-college-lab11.onrender.com/api-docs)  
> **Лабораторна робота №11 (Live Render API):** [https://it-college-lab11.onrender.com/api/v1/todoItem](https://it-college-lab11.onrender.com/api/v1/todoItem)

---

## Структура репозиторію

```
it_college_web/
├── index.html                  # Головна сторінка-портал з навігацією по всіх роботах
├── styles.css                  # Стилізація головної сторінки-хабу
├── package.json                # Конфігурація npm та компілятор Dart Sass
├── lab3/                       # Лабораторна робота №3 (CSS Grid та SCSS)
│   ├── index.html
│   ├── scss/styles.scss
│   ├── css/styles.css
│   └── images/
├── lab4/                       # Лабораторна робота №4 (Функції у JavaScript)
│   ├── index.html
│   └── main.js
├── lab5/                       # Лабораторна робота №5 (ООП в JavaScript, ES6 класи)
│   ├── index.html
│   ├── index.js
│   └── models/
├── lab6/                       # Лабораторна робота №6 (DOM, події, TODO список)
│   ├── index.html
│   ├── css/style.css
│   ├── js/index.js
│   └── img/sprite.svg
├── lab7/                       # Лабораторна робота №7 (Fetch API, робота з MockAPI)
│   ├── index.html
│   ├── css/style.css
│   ├── js/index.js
│   └── img/sprite.svg
├── lab8/                       # Лабораторна робота №8 (TypeScript, Webpack, Repository Pattern)
│   ├── index.html
│   ├── package.json
│   ├── tsconfig.json
│   ├── webpack.config.js
│   ├── dist/bundle.js
│   ├── img/sprite.svg
│   └── src/
│       ├── index.ts
│       ├── models/Todo.ts
│       ├── repositories/TodoRepository.ts
│       ├── repositories/ApiTodoRepository.ts
│       └── scss/style.scss
├── lab9/                       # Лабораторна робота №9 (Angular 21 SPA, Signals, RxJS, HttpClient)
│   ├── index.html
│   ├── package.json
│   ├── angular.json
│   ├── dist/lab9/browser/
│   └── src/
│       ├── index.html
│       ├── main.ts
│       ├── styles.scss
│       └── app/
│           ├── app.ts
│           ├── app.html
│           ├── app.scss
│           ├── app.config.ts
│           ├── models/todo.model.ts
│           └── services/todo.service.ts
├── lab10/                      # Лабораторна робота №10 (Node.js HTTP Server, REST API, CORS)
│   ├── index.html
│   ├── package.json
│   ├── data.js
│   └── server.js
├── lab11/                      # Лабораторна робота №11 (Express.js REST API CRUD, Swagger/OpenAPI)
│   ├── index.html
│   ├── package.json
│   ├── data.js
│   └── server.js
└── README.md
```

---

## Лабораторна робота №3: «Адаптивна верстка веб-сторінки з використанням CSS Grid та SCSS»

- **Тема:** Побудова адаптивної сітки на базі CSS Grid Layout та використання розширених можливостей препроцесора SCSS.
- **Мета:** Закріпити навички створення адаптивної верстки веб-сторінок із використанням CSS Grid та медіа-запитів. На прикладі головної сторінки сайту `lpnu.ua` проаналізувати принципи реалізації адаптивного макету та відтворити блок «Новини університету» з елементу `div.main-container`.
- **Реалізація брейкпоінтів:**
  - **Mobile (< 768px):** 1 колонка новин
  - **Tablet (768px – 1023px):** 2 колонки новин
  - **Desktop (&ge; 1024px):** 4 колонки новин
- **SCSS елементи:**
  - Змінні `$primary-color`, `$secondary-color`, `$text-color`, розміри шрифтів.
  - Асоціативний масив `$breakpoints: ( mobile: 576px, tablet: 768px, desktop: 1024px )`.
  - Міксин `@mixin respond-to($breakpoint)`.

### Запуск компіляції SCSS:
```bash
# Встановлення залежностей
npm install

# Одноразова компіляція SCSS у CSS
npm run build:lab3

# Режим автоматичного відстеження змін (Watch Mode)
npm run watch:lab3
```

---

## Лабораторна робота №10: «Створення серверного застосунку на Node.js»

- **Тема:** Розробка власного HTTP-сервера за допомогою Node.js та створення REST API.
- **Мета:** Ознайомитися з основами середовища виконання Node.js, принципами роботи Event Loop, модульними стандартами (ES Modules), налаштуванням CORS та розгортанням веб-сервісів на платформі хмарного хостингу Render.com.
- **Студент:** Цвик Віктор (КН-310, `userId: 28`)
- **Ендпоінти API:**
  - `GET /` — HTML-сторінка перевірки стану сервера
  - `GET /api/v1/todoItem` — повернення масиву завдань у форматі JSON
  - `OPTIONS /api/v1/todoItem` — обробка попередніх preflight запитів CORS (HTTP 204)
- **Хмарний хостинг (Render.com):**
  - **Live URL:** [https://it-college-lab10.onrender.com](https://it-college-lab10.onrender.com)
  - **API Endpoint:** [https://it-college-lab10.onrender.com/api/v1/todoItem](https://it-college-lab10.onrender.com/api/v1/todoItem)
- **Запуск локально:**
  ```bash
  cd lab10
  npm start
  ```

---

## Лабораторна робота №11: «Розробка REST API без бази з використанням Express.js»

- **Тема:** Створення REST API з CRUD-операціями на Express.js та документування за допомогою Swagger / OpenAPI 3.0.
- **Студент:** Цвик Віктор (КН-310, `userId: 28`)
- **Ендпоінти API:**
  - `GET /api/v1/todoItem` — отримати список завдань (`200 OK`)
  - `GET /api/v1/todoItem/:id` — отримати одне завдання за ID (`200 OK` / `404 Not Found`)
  - `POST /api/v1/todoItem` — створити нове завдання (`201 Created` / `400 Bad Request`)
  - `PUT /api/v1/todoItem/:id` — повністю оновити завдання (`200 OK` / `400 Bad Request` / `404 Not Found`)
  - `DELETE /api/v1/todoItem/:id` — видалити завдання (`204 No Content` / `404 Not Found`)
  - `GET /api-docs` — інтерактивна документація Swagger UI
- **Хмарний хостинг (Render.com):**
  - **Swagger UI:** [https://it-college-lab11.onrender.com/api-docs](https://it-college-lab11.onrender.com/api-docs)
  - **Live URL:** [https://it-college-lab11.onrender.com](https://it-college-lab11.onrender.com)
  - **API Endpoint:** [https://it-college-lab11.onrender.com/api/v1/todoItem](https://it-college-lab11.onrender.com/api/v1/todoItem)
- **Запуск локально:**
  ```bash
  cd lab11
  npm install
  npm run dev
  ```

