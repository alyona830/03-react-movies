# 03-react-movies

Застосунок пошуку фільмів за ключовим словом (TMDB API).

## Запуск

1. Встановити залежності:

   ```bash
   npm install
   ```

2. Створити файл `.env` у корені проєкту (на основі `.env.example`)
   і вказати токен доступу TMDB (Read Access Token):

   ```env
   VITE_TMDB_TOKEN=your_tmdb_read_access_token_here
   ```

   Токен не зберігається в коді та не потрапляє в git
   (файл `.env` додано до `.gitignore`).

3. Запустити застосунок:

   ```bash
   npm run dev
   ```

4. Перевірка збірки:

   ```bash
   npm run build
   ```

## Функціонал

- Пошук фільмів через TMDB API (`src/services/movieService.ts`, axios,
  токен передається у заголовку `Authorization: Bearer ...`).
- Компоненти: `SearchBar`, `MovieGrid`, `MovieModal`, `Loader`,
  `ErrorMessage` — кожен у власній папці `src/components/<Name>/`
  з файлом компонента `.tsx` та стилями `.module.css`.
- Порожній запит та відсутність результатів — повідомлення
  через `react-hot-toast`.
- Модальне вікно фільму рендериться через `createPortal`,
  закривається по `ESC`, кліку по кнопці та кліку поза модалкою,
  блокує скрол сторінки на час відкриття.
