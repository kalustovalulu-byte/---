# Human Tracker Web

Гибридный проект для трекинга движений человека:

- `frontend/` запускает MediaPipe Pose прямо в браузере и считает движения в реальном времени.
- `backend/` на FastAPI принимает только результаты, сохраняет их в SQLite и отдает статистику.

## Структура

```text
human_tracker_web1/
├── backend/
│   ├── main.py
│   ├── database.py
│   ├── schemas.py
│   ├── crud.py
│   └── requirements.txt
├── frontend/
│   ├── index.html
│   ├── css/style.css
│   └── js/
│       ├── camera.js
│       ├── detector.js
│       └── app.js
├── README.md
└── .env
```

## Скелетный трекинг в браузере

Для реализации скелетного трекинга движений в веб-приложении в этом проекте используется **MediaPipe Solutions для JavaScript**.

### Основной инструмент: MediaPipe Pose

MediaPipe Pose распознает **33 ключевые точки** тела человека и возвращает координаты суставов в реальном времени.

В проекте это используется так:

- `frontend/js/detector.js` инициализирует объект `Pose` из MediaPipe.
- `frontend/js/camera.js` получает видеопоток через `getUserMedia()`.
- `frontend/js/app.js` отправляет кадры из `<video>` в модель, получает landmarks и рисует скелет на `<canvas>`.

### Веб-стандарты, которые участвуют

1. `getUserMedia()` получает доступ к веб-камере.
2. `<video>` принимает поток с камеры.
3. `<canvas>` служит холстом для рисования точек и соединений.

### CDN-подключение MediaPipe

Во фронтенде используются CDN-скрипты:

```html
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/drawing_utils/drawing_utils.js" crossorigin="anonymous"></script>
<script src="https://cdn.jsdelivr.net/npm/@mediapipe/pose/pose.js" crossorigin="anonymous"></script>
```

- `pose.js` отвечает за скелетный трекинг.
- `drawing_utils.js` рисует точки и линии скелета на `canvas`.

## Что уже реализовано

- захват изображения с веб-камеры в браузере;
- запуск MediaPipe Pose через CDN;
- отрисовка ключевых точек и линий скелета;
- базовая логика определения приседания по углу в колене;
- отправка каждого повторения на FastAPI;
- сохранение событий в SQLite;
- API для чтения статистики пользователя;
- единая точка входа: FastAPI отдает и API, и фронтенд.

## Запуск в VS Code

1. Откройте папку [human_tracker_web1](C:/Users/kalus/.vscode/human_tracker_web1) в VS Code.
2. Откройте встроенный терминал.
3. Создайте виртуальное окружение:

```powershell
python -m venv .venv
```

4. Установите зависимости:

```powershell
.\.venv\Scripts\python.exe -m pip install -r backend\requirements.txt
```

5. Запустите сервер:

```powershell
.\.venv\Scripts\python.exe -m uvicorn backend.main:app --reload
```

6. Откройте в браузере [http://127.0.0.1:8000](http://127.0.0.1:8000)

## API

- `GET /api/health` - проверка, что сервер работает.
- `POST /api/events` - сохранить событие повторения.
- `GET /api/stats/{user_id}` - получить сводную статистику по пользователю.

Пример тела запроса:

```json
{
  "user_id": "user_demo",
  "exercise_type": "squat",
  "repetitions": 1,
  "knee_angle": 88,
  "confidence": 0.91
}
```

## Идеи для следующего шага

- добавить несколько упражнений;
- хранить историю тренировок;
- перейти с SQLite на PostgreSQL;
- добавить WebSocket для live-dashboard;
- добавить профили пользователей и авторизацию.
