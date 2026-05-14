# Лабораторная работа 1: Python + Git + GitHub

## Запуск проекта.

1. Создать виртуальное окружение:
   - Windows: `py -m venv .venv`
   - macOS/Linux: `python3 -m venv .venv`
2. Активировать окружение:
   - Windows: `.venv\Scripts\activate`
   - macOS/Linux: `source .venv/bin/activate`
3. Установить зависимости: `pip install -r requirements.txt`
4. Запустить приложение: `python src/app.py`
5. Проверить качество кода: `ruff check .`
6. Запустить тесты: `pytest`