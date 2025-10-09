## Дипломный проект часть 3
<hr>

## Студент: Дмитрий Артеев

## <h>Когорта: #26_FS</h>
<hr>

## Автоматизация тестирования сайта "Stellar Burgers"

# Этот проект содержит автотесты для сайта "Stellar Burgers" (https://stellarburgers.nomoreparties.site/), написанные с использованием **Selenium WebDriver**, **Pytest** и паттерна **Page Object Model (POM)**.


Подробное описание компонентов
Корневые файлы:

    .gitignore — конфигурация системы контроля версий Git

    conftest.py — содержит фикстуры и настройки для тестирования

    README.md — документация проекта

    requirements.txt — список всех необходимых зависимостей

Папка locators:
Содержит файлы с локаторами (XPath, CSS селекторы, ID) для элементов интерфейса:

    login_page_locators.py — локаторы для страницы авторизации

    main_page_elements.py — локаторы элементов главной страницы

    order_feed_locators.py — локаторы для работы с заказами

    password_reset_flow_locators.py — локаторы для сброса пароля

    user_profile_locators.py — локаторы профиля пользователя

Папка pages:
Содержит классы-страницы (Page Object):

    account_page.py — методы для работы со страницей аккаунта

    base_page.py — базовый класс для всех страниц

    feed_page.py — методы для работы с лентой заказов

    forgot_password_page.py — методы для восстановления пароля

    login_page.py — методы для страницы входа

    main_page.py — методы для главной страницы

    reset_password_page.py — методы для сброса пароля

Папка tests:
Содержит тестовые сценарии:

    test_authentication.py — тесты авторизации и регистрации

    test_main_page.py — тесты функционала главной страницы

    test_order_management.py — тесты управления заказами

Папка utils:
Содержит вспомогательные утилиты:

    urls.py — константы URL для API и интерфейса

    user_operations.py — вспомогательные функции для работы с пользователями

Все папки содержат файл __init__.py для возможности импорта модулей как пакетов.


## <h>Инструкция по запуску:</h>

### <h>1. Установите зависимости:</h>

> pip install -r requirements.txt</h>

### <h>2. Запустить все тесты и записать отчет:</h>

> pytest --alluredir=allure_results

### <h>3. Посмотреть отчет по прогону html</h>

> allure serve allure_results