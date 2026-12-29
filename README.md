# Stellar Burgers · Unit

Проверяю, как конструктор рассчитывает цену, меняет порядок ингредиентов и формирует чек. Тесты работают локально без браузера и сервера.

## Что внутри

- [Расчёт цены и чек](tests/test_burger.py) — две половинки булочки, ингредиенты и их порядок. Для сравнения дробных цен использую `pytest.approx` с абсолютным допуском 1e-8.
- [Булочки](tests/test_bun.py) и [ингредиенты](tests/test_ingredient.py) — имя, тип и цена на параметризованных данных.
- [Каталог](tests/test_database.py) — состав и количество позиций.

Локальный прогон на Python 3.12 — 19 пройденных кейсов. Покрытие исполняемых строк модулей bun, burger, database и ingredient — 67 из 67. Метрика относится только к этим четырём модулям.

## Запуск

Python 3.12. Выполняй команды из корня этого репозитория в отдельном виртуальном окружении.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pytest --collect-only -q tests
```

В Linux или macOS для активации используй `source .venv/bin/activate`. Ожидается 19 кейсов.

```sh
python -m pytest -q tests --cov=bun --cov=burger --cov=database --cov=ingredient --cov-report=term-missing
```

[GitHub Actions](.github/workflows/checks.yml) запускает юнит-тесты и выводит покрытие.
