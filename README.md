# ToDo API — пользователи и задачи

Учебный REST API на FastAPI для базовой работы с пользователями и задачами. Хранение реализовано в памяти процесса, с `asyncio.Lock` для последовательного изменения коллекций.

## Запуск

Python 3.10+:

```bash
git clone https://github.com/Vegas30/todo_users.git
cd todo_users
python -m venv .venv
```

Активируйте окружение (PowerShell: `.venv\Scripts\Activate.ps1`; Linux/macOS: `source .venv/bin/activate`).

```bash
python -m pip install fastapi uvicorn
python -m uvicorn main:app --reload
```

Swagger UI: http://127.0.0.1:8000/docs

## API

| Метод | Путь |
|---|---|
| POST, GET | `/users` |
| POST, GET | `/tasks` |
| GET, PATCH, DELETE | `/tasks/{task_id}` |
| POST | `/tasks/{task_id}/cancel` |

Создайте пользователя (например, JSON `{"username":"иван"}`), затем задачу с его `owner_id` и `title`. Списки задач фильтруются по владельцу. Поддерживаются статусы «в процессе», «выполнено», «отменена».

## Статус

Небольшой учебный прототип в одном файле `main.py`: нет постоянного хранения, аутентификации, фиксированного списка зависимостей и автоматических тестов. После перезапуска данные теряются. Следующий этап — обработка ошибок отсутствующего владельца, корректная частичная валидация PATCH и перенос на БД с тестами. 
