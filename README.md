# Учёт сотрудников

Приложение на Django для учёта ФИО, должности и даты приёма на работу. Данные хранятся в PostgreSQL.

## Запуск в PowerShell

Запустите Docker Desktop. В папке проекта выполните команды ниже.

```powershell
py -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

При первом запуске задайте пароль в строке `POSTGRES_PASSWORD` файла `.env`. Запустите базу и дождитесь её готовности.

```powershell
docker compose up -d
docker compose exec db pg_isready -h 127.0.0.1 -U corporate_is
```

После сообщения `accepting connections` выполните команды ниже.

```powershell
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Откройте [панель администратора](http://127.0.0.1:8000/admin/) и добавьте сотрудников в разделе Employees.

## Идея мини-ИС

Справочник отделов с историей переводов. Кадровик фиксирует смену отдела, а руководитель видит состав команды на выбранную дату.
