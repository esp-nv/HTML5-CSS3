# HTML5 & CSS3 – Модерен уеб дизайн, Flexbox, CSS Grid и Responsive UI

Тази директория представя ключовите концепции на **HTML5** и **CSS3** за изграждане на семантични, достъпни и адаптивни потребителски интерфейси, придружени от **5 авторски практически задачи и техните пълни HTML5/CSS3 имплементации**.

---

## 🛠️ Ключови технологии и концепции

* **Семантичен HTML5 и достъпност (a11y):** Използване на `<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`, коректна йерархия на заглавията и ARIA атрибути.
* **CSS Box Model и архитектура:** Управление на `box-sizing: border-box`, специфичност на селекторите, CSS променливи (`--custom-properties`) и BEM методология за именуване на класове.
* **Модерни Layout системи:** Едноизмерно подреждане с **Flexbox** (`display: flex`, `gap`, `justify-content`, `align-items`) и двуизмерни мрежи с **CSS Grid** (`grid-template-columns`, `repeat(auto-fit, minmax(...))`).
* **Адаптивен дизайн (Responsive Web Design):** Mobile-first подход, относителни мерни единици (`rem`, `em`, `vh`, `vw`, `%`), плавна типография (`clamp()`) и `@media` заявки.
* **Форми и интерактивност:** HTML5 вградена валидация (`required`, `pattern`, `type="email"`), псевдокласове (`:hover`, `:focus-visible`, `:valid`, `:invalid`) и плавни CSS преходи (`transition`, `@keyframes`).

---

## 📋 5 авторски практически задачи и решения

### Задача 1: Семантична структура на страница и ARIA достъпност
**Условие:** Изградете скелет на модерна уеб страница, използвайки изцяло семантични HTML5 тагове (`<header>`, `<nav>`, `<main>`, `<article>`, `<aside>`, `<footer>`), правилни мета тагове за адаптивност (`viewport`) и достъпна навигация с `aria-label`.

```html
<!DOCTYPE html>
<html lang="bg">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>TechPulse – Инженерен Блог</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header class="site-header">
        <a href="/" class="logo">TechPulse</a>
        <nav aria-label="Основна навигация">
            <ul class="nav-list">
                <li><a href="#articles">Статии</a></li>
                <li><a href="#architecture">Архитектура</a></li>
                <li><a href="#contact">Контакти</a></li>
            </ul>
        </nav>
    </header>

    <main id="main-content" class="container">
        <section id="articles" aria-labelledby="articles-heading">
            <h1 id="articles-heading">Последни публикации</h1>
            <article class="post-card">
                <header>
                    <h2>Модерни CSS Layout техники</h2>
                    <time datetime="2026-12-05">5 декември 2026</time>
                </header>
                <p>Как да комбинираме Flexbox и CSS Grid за предвидими интерфейси.</p>
            </article>
        </section>

        <aside aria-label="Популярни теми">
            <h2>Категории</h2>
            <ul>
                <li>HTML5 &amp; Accessibility</li>
                <li>CSS Grid &amp; Flexbox</li>
            </ul>
        </aside>
    </main>

    <footer class="site-footer">
        <p>&copy; 2026 TechPulse. Всички права запазени.</p>
    </footer>
</body>
</html>
```

---

### Задача 2: Адаптивна навигационна лента с Flexbox (`Navbar`)
**Условие:** Стилизирайте навигационна лента с **Flexbox**, която подравнява логото вляво и линковете вдясно, използва CSS променливи за цветовата палитра и преминава във вертикално подреждане при екрани под `640px`.

```css
:root {
    --bg-surface: #0f172a;
    --text-primary: #f8fafc;
    --accent: #38bdf8;
    --spacing-md: 1rem;
}

*, *::before, *::after {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

.site-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: var(--spacing-md) 2rem;
    background-color: var(--bg-surface);
    color: var(--text-primary);
}

.logo {
    font-size: 1.5rem;
    font-weight: 700;
    color: var(--accent);
    text-decoration: none;
}

.nav-list {
    display: flex;
    gap: 1.5rem;
    list-style: none;
}

.nav-list a {
    color: var(--text-primary);
    text-decoration: none;
    transition: color 0.2s ease;
}

.nav-list a:hover,
.nav-list a:focus-visible {
    color: var(--accent);
}

@media (max-width: 640px) {
    .site-header {
        flex-direction: column;
        gap: var(--spacing-md);
    }

    .nav-list {
        flex-direction: column;
        align-items: center;
        gap: 0.75rem;
    }
}
```

---

### Задача 3: Автоматично адаптивна галерия от карти с CSS Grid (`auto-fit` & `minmax`)
**Условие:** Създайте портфолио решетка от карти с **CSS Grid**, която автоматично променя броя на колоните според ширината на екрана без нужда от множество `@media` правила (`repeat(auto-fit, minmax(280px, 1fr))`), и добавете плавен ефект при посочване (`transform` и `box-shadow`).

```html
<section class="projects-grid">
    <article class="project-card">
        <h3>StudentManagement</h3>
        <p>Уеб система за управление на учебен процес с ASP.NET Core MVC.</p>
        <span class="tag">C# / MVC</span>
    </article>
    <article class="project-card">
        <h3>EnterpriseReportSystem</h3>
        <p>Корпоративна платформа за финансови отчети и динамични теми.</p>
        <span class="tag">EF Core / CSS3</span>
    </article>
    <article class="project-card">
        <h3>Dev-Library</h3>
        <p>Инженерна база от знания с автоматизирана валидация на линкове.</p>
        <span class="tag">.NET 9 / Markdown</span>
    </article>
</section>
```

```css
.projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 1.5rem;
    padding: 2rem;
    max-width: 1200px;
    margin: 0 auto;
}

.project-card {
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    padding: 1.5rem;
    border-radius: 12px;
    background: #ffffff;
    border: 1px solid #e2e8f0;
    box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.05);
    transition: transform 0.25s ease, box-shadow 0.25s ease;
}

.project-card:hover {
    transform: translateY(-4px);
    box-shadow: 0 12px 20px -5px rgba(0, 0, 0, 0.12);
}

.tag {
    align-self: flex-start;
    margin-top: 1rem;
    padding: 0.25rem 0.75rem;
    font-size: 0.85rem;
    font-weight: 600;
    border-radius: 999px;
    background-color: #e0f2fe;
    color: #0369a1;
}
```

---

### Задача 4: Контактна форма с вградена HTML5 валидация и `:focus-visible` стилове
**Условие:** Изградете достъпна форма за регистрация/контакт със свързани `<label for="...">` елементи, задължителни полета (`required`), проверка на формат (`type="email"`, `minlength`) и визуална обратна връзка чрез `:focus-visible` и `:user-invalid`.

```html
<form class="contact-form" action="#" method="post">
    <div class="form-group">
        <label for="full-name">Име и фамилия</label>
        <input id="full-name" name="fullName" type="text" required minlength="3" placeholder="Иван Петров">
    </div>

    <div class="form-group">
        <label for="email">Имейл адрес</label>
        <input id="email" name="email" type="email" required placeholder="ivan@example.com">
    </div>

    <div class="form-group">
        <label for="message">Съобщение</label>
        <textarea id="message" name="message" rows="4" required minlength="10"></textarea>
    </div>

    <button type="submit" class="btn-primary">Изпрати</button>
</form>
```

```css
.contact-form {
    max-width: 480px;
    margin: 2rem auto;
    display: flex;
    flex-direction: column;
    gap: 1.25rem;
}

.form-group {
    display: flex;
    flex-direction: column;
    gap: 0.4rem;
}

.form-group input,
.form-group textarea {
    padding: 0.75rem;
    border: 1.5px solid #cbd5e1;
    border-radius: 8px;
    font: inherit;
}

.form-group input:focus-visible,
.form-group textarea:focus-visible {
    outline: none;
    border-color: #0284c7;
    box-shadow: 0 0 0 3px rgba(2, 132, 199, 0.2);
}

.form-group input:user-invalid {
    border-color: #dc2626;
}

.btn-primary {
    padding: 0.85rem 1.5rem;
    background-color: #0284c7;
    color: #ffffff;
    border: none;
    border-radius: 8px;
    font-weight: 600;
    cursor: pointer;
    transition: background-color 0.2s ease;
}

.btn-primary:hover {
    background-color: #0369a1;
}
```

---

### Задача 5: Плавна типография (`clamp()`) и тъмна тема (`prefers-color-scheme`)
**Условие:** Реализирайте автоматично превключване между светла и тъмна тема чрез CSS променливи и медийната заявка `@media (prefers-color-scheme: dark)`, в комбинация с плавно мащабиране на заглавията чрез `clamp()`.

```css
:root {
    --page-bg: #f8fafc;
    --card-bg: #ffffff;
    --text-main: #0f172a;
    --text-muted: #475569;
}

@media (prefers-color-scheme: dark) {
    :root {
        --page-bg: #090d16;
        --card-bg: #1e293b;
        --text-main: #f1f5f9;
        --text-muted: #94a3b8;
    }
}

body {
    background-color: var(--page-bg);
    color: var(--text-main);
    font-family: system-ui, -apple-system, sans-serif;
    line-height: 1.6;
}

h1 {
    font-size: clamp(1.75rem, 3vw + 1rem, 3rem);
    line-height: 1.2;
}

p {
    color: var(--text-muted);
    font-size: clamp(1rem, 0.5vw + 0.9rem, 1.125rem);
}
```
