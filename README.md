# Сотрудники и отделы

Учебный REST API на Django REST Framework и PostgreSQL. У сотрудника может быть один отдел. При удалении отдела сотрудники сохраняются.

## Запуск в PowerShell

Запустите Docker Desktop. В папке проекта создайте окружение и установите зависимости.

```powershell
py -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

При первом запуске скопируйте `.env.example` в `.env` и заполните `POSTGRES_PASSWORD`. Запустите базу и дождитесь ответа `accepting connections`.

```powershell
docker compose up -d
docker compose exec db pg_isready -h 127.0.0.1 -U corporate_is
```

Примените миграции. Загрузку примеров и создание администратора выполняйте только для новой базы.

```powershell
python manage.py migrate
python manage.py loaddata demo_employees
python manage.py createsuperuser
python manage.py runserver
```

## Проверка API

Откройте [API](http://127.0.0.1:8000/api/) или выполните запросы во втором терминале.

```powershell
curl.exe http://127.0.0.1:8000/api/employees/
curl.exe http://127.0.0.1:8000/api/departments/
```

GET возвращает список, POST создаёт запись. Для изменения и удаления добавьте идентификатор к адресу, например `/api/employees/4/`, и используйте PATCH или DELETE. Интерфейс рассчитан на локальную проверку без авторизации.

## Идея мини-ИС

Справочник с историей переводов. Кадровик фиксирует смену отдела, а руководитель видит состав команды на выбранную дату.
