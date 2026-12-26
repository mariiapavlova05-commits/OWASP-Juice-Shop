# OWASP Juice Shop: Звіт про проходження завдань

Практичний звіт із запуску та проходження базових завдань **OWASP Juice Shop** у власному віртуальному середовищі (Kali Linux + Docker).

## 1. Підготовка та запуск (Setup)

Запуск локального контейнера через Docker:

```bash
docker run --rm -p 3000:3000 bkimminich/juice-shop
```

Перевірка доступності сервера, мовного файлу та основного бандлу:

```bash
curl -I http://localhost:3000/
curl -s http://localhost:3000/assets/i18n/en.json | head -c 200
curl -I http://localhost:3000/main.js
```

* Запуск контейнера: `![docker_run](screenshots/JuiceShop_docker_run.png)`
* Перевірка API / ресурсів: `![curl_check](screenshots/JuiceShop_curl_check.png)`

> **Примітка щодо середовища:** під час першого відкриття у Firefox спостерігалося неповне відображення ключів локалізації (`TITLE_ALL_PRODUCTS`), тоді як сервер і API відповідали коректно (`200 OK`). Подальше проходження виконано у чистому/альтернативному вікні браузера на `http://localhost:3000`.

## 2. Пошук дошки результатів (Score Board)

1. У DevTools (`Debugger` / `Sources`) у файлі `main.js` виконано пошук за ключовим словом `score-board`.
2. Перехід за адресою `http://localhost:3000/#/score-board` відкрив список завдань та зарахував челендж **Score Board**.

* Пошук у `main.js`: `![scoreboard_search](screenshots/JuiceShop_scoreboard_search.png)`
* Відкритий Score Board: `![scoreboard](screenshots/JuiceShop_scoreboard.png)`

## 3. Рівень 1: Базові вразливості

### DOM XSS

* **Завдання:** виконати DOM XSS-атаку.

* **Payload у полі Search:**

  ```html
  <iframe src="javascript:alert('xss')">
  ```

* **Результат:** з'явилося модальне вікно `alert('xss')`, челендж **DOM XSS** зараховано.

* Результат атаки: `![dom_xss](screenshots/JuiceShop_DOMXSS.png)`

### Витік конфіденційних даних (`/ftp`)

* **Завдання:** виявити та завантажити конфіденційний файл із відкритої директорії.

* **Дії:** відкрито `http://localhost:3000/ftp` та завантажено файл `acquisitions.md` (челендж **Confidential Document**).

* Лістинг `/ftp`: `![ftp_list](screenshots/JuiceShop_ftp_01.png)`

## 4. Рівень 2: Злам акаунтів (Authentication)

### Адмінська панель (SQL Injection)

* **Завдання:** увійти в обліковий запис адміністратора без знання пароля.

* **Дії:** на сторінці `http://localhost:3000/#/login` у полі **Email** введено `' or 1=1--`, у полі **Password** — довільне значення.

* **Результат:** умова `1=1` та коментування залишку запиту (`--`) дозволили пройти автентифікацію під адміністратором, челендж **Login Admin** зараховано.

* Форма входу: `![admin_sqli_form](screenshots/JuiceShop_AdminLoginSQLi_form.png)`

* Вхід та зарахування: `![admin_sqli](screenshots/JuiceShop_AdminLoginSQLi.png)`

## 5. Підсумок

* Загальний стан виконаних завдань на Score Board: `![scoreboard_solved](screenshots/JuiceShop_scoreboard_solved.png)`

## 6. Короткі рекомендації щодо захисту

* Використовувати параметризовані запити або ORM без конкатенації користувацького вводу в SQL.
* Застосовувати контекстне екранування та санітизацію даних для запобігання XSS.
* Обмежити публічний доступ до службових директорій (`/ftp`), бекапів та технічних файлів.