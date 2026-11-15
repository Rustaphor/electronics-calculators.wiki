![Python only](https://img.shields.io/badge/Python-wiki-blue?logo=python)

Интерпретатор **Python** предоставляет собственную встроенную возможность [создания изолированных сред venv][1] для приложений. Возможно это не будет работать во всех случаях, но определнно самый простой способ без всяких **Conda** и **Docker**.

## Создание и настройка среды venv для блокнотов

Предполагается, что у Вас уже имеется установленный локально [интерпертатор Python][2] c менеджером пакетов **Pip**. Все команды ниже предполагается запускать из корневой директории проекта.


### 1. Генерация файла `requirements.txt`

Если файл `.devcontainer/requirements.txt` еще не создан (отсутствует), его необходимо сгенерировать из файла `environment.yml` (от [Conda][3])

```bash
python3 .devcontainer/parse_deps.py
```

### 2. Создание среды venv

[Cреда venv][1] создается средствами **Python** в поддиректории `.venv` проекта командой ниже

```bash
python3 -m venv ./.venv
```

Далее требуется активировать среду и запустить пакетный менеджер для установки необходимых зависимостей.

```bash
./.venv/Scripts/activate.bat
./.venv/Scripts/pip install -r ./.devcontainer/requirements.txt
```
Первая строка работает в ОС _Windows_, для других ОС, см. [документиацию по venv][1]

> [!NOTE]
> Для запуска скриптов Python в изолированной среде venv требуется:
> 1. Единожды активировать переменное окружение `.venv/Scripts/[Aa]ctivate[.ps1|bat]` (зависит от текущей операционной системы и настроек);
> 2. Далее всякий раз запускать интерпретатор Python и все прочие утилиты из директории `./venv/Scripts` явно, например:
> ```bash
> ./.venv/Scripts/python my_script.py
> ```

### 3. Запуск Jyputer Lab

Все скрипты **Python** в том числе блокноты **Jupyter** запускаются в среде venv запускаются в два этапа:

1. Единожды активировать переменное окружение `.venv/Scripts/[Aa]ctivate[.ps1|bat]` (зависит от текущей операционной системы и настроек, подробнее в [документации venv][1]);
 
2. Далее всякий раз сам python и прочие утилиты запускать с явным указанием директории `./venv/Scripts`, например:
    ```bash
    ./.venv/Scripts/jupyter notebook
    ```


Вариант очень простой, работет без каких-либо контейнеров и Conda, а только средствами Python.
Для создания среды в VS соde нужно вызвать команду `Python: Create Environment...`
https://github.com/openai/openai-cookbook/blob/main/AGENTS.md

[1]: https://docs.python.org/3.15/library/venv.html "venv — Creation of virtual environments"
[2]: https://www.python.org/ "Python Official website"
[3]: Miniconda-создание-своего-окружения-Python.md "Окружение Miniconda"