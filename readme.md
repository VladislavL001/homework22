# Django Catalog Project

## Описание проекта
Учебный проект на Django для создания веб-приложения каталога с использованием Bootstrap для стилизации.

## Структура проекта
project/  
├── catalog/ # Основное приложение  
├── templates/ # HTML шаблоны  
├── static/ # Статические файлы (CSS, JS, изображения)  
├── venv/ # Виртуальное окружение (в .gitignore  
├── manage.py  
├── requirements.txt  
└── README.md  


## Технологии
- Python 3.8+
- Django 4.2+
- Bootstrap 5
- Git с использованием GitFlow

## Установка и запуск

### 1. Клонирование репозитория
```bash
git clone <repository-url>
cd <project-directory>
```

## Технологии
- Python 3.8+
- Django 4.2+
- Bootstrap 5
- Git с использованием GitFlow

## Установка и запуск

### 1. Клонирование репозитория
```bash
git clone <repository-url>
cd <project-directory>
```

### 2. Настройка виртуального окружения
```bash
# Создание виртуального окружения
python -m venv venv

# Активация (Windows)
venv\Scripts\activate

# Активация (Linux/Mac)
source venv/bin/activate
```

### 3. Установка зависимостей
```bash
pip install -r requirements.txt
```

### 4. Настройка проекта Django
```bash
# Создание проекта (если не создан)
django-admin startproject config .

# Создание приложения catalog
python manage.py startapp catalog
```

### 5. Настройка базы данных
```bash
python manage.py migrate
```

### 6. Запуск сервера разработки
```bash
python manage.py runserver
```

## Лицензия
Учебный проект.
