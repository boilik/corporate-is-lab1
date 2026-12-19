# Учёт сотрудников

Django, PostgreSQL и REST API для сотрудников и отделов. Для работы нужны Python 3.14 и Docker Desktop.

## Запуск в PowerShell

```powershell
py -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
Copy-Item .env.example .env
```

Создавайте .env только при первой настройке. Укажите свой длинный случайный SECRET_KEY, задайте одинаковый пароль в POSTGRES_PASSWORD и DATABASE_URL. Для пароля удобно использовать буквы и цифры. Секреты храните локально. Порт базы на компьютере — 5435.

```powershell
docker compose up -d
docker compose exec db pg_isready -h 127.0.0.1 -U corporate_is
```

После ответа `accepting connections` выполните миграции. Загрузку примеров и создание администратора выполняйте только в новой базе.

```powershell
python manage.py migrate
python manage.py loaddata demo_employees
python manage.py createsuperuser
python manage.py runserver
```

Проверка во втором терминале

```powershell
curl.exe http://127.0.0.1:8000/api/employees/
curl.exe http://127.0.0.1:8000/api/departments/
```

В [админке](http://127.0.0.1:8000/admin/) можно задать телефон пользователя и выбрать сотрудника. Для локальной разработки используется config.settings.dev. В prod задайте реальные ALLOWED_HOSTS, настройте HTTPS и доверенный прокси. Проверка конфигурации выполняется командой `python manage.py check --deploy --settings=config.settings.prod`. API открыт для учебной работы на локальном компьютере.

## Почему потребовалась новая база

В старой базе первая миграция admin уже была применена со ссылкой на auth_user. После замены модели пользователя та же миграция стала зависеть от accounts.0001_initial. База считала admin выполненной раньше её новой зависимости, и Django остановил миграции с InconsistentMigrationHistory. В отдельной учебной базе сохранили отделы и сотрудников, заново создали таблицы с accounts_user и вернули записи. В новом проекте модель пользователя лучше выбрать до первой миграции.

## Проверка SQL

В режиме разработки откройте /api/employees/ в браузере и выберите SQL на панели справа. Для замера к трём исходным сотрудникам добавили ещё десять.

| Список из 13 сотрудников | Всего запросов | Похожих | В группах дублей |
| --- | ---: | ---: | ---: |
| До исправления | 15 | 13 | 13 |
| С select_related("department") | 2 | 0 | 0 |

Раньше поле department_name загружало отдел отдельно для каждого сотрудника. Запрос к первому отделу выполнился 6 раз, ко второму — 7. Теперь Django получает сотрудников и отделы одним JOIN. Ещё один запрос нужен для выбора отдела в HTML-форме DRF.

Создание сотрудника записывается с уровнем INFO, удаление — WARNING. Уровень задаётся через LOG_LEVEL в .env.
