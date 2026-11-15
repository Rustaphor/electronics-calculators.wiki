
![Python only](https://img.shields.io/badge/Python-wiki-blue?logo=python)

## Что такое Docker

[Docker][1] — это инструмент, который запускает программы в изолированных контейнерах (виртуальные машины), в которых.  «упакованно» все необходимое окружение (библиотеки, программы, компоненты определенных версий, всевозможные настройки и прочее) для разработки и/или запуска приложений. Содержимое контейнера не зависит от текущей операционной системы  (_Windows_, _macOS_ и _Linux_) или настроек.

**Docker** позволяет единожды собрать нужное окружение и запускать его где угодно — без возни с ручной установкой _Python_, _Jupyter_ и прочих зависимостей.

### Основные преимущества Docker

| Преимущество | Почему это удобно |
| --- | --- |
| Изоляция | Всё, что нужно для работы, живёт внутри контейнера: программы не «лезут» в вашу систему и не конфликтуют между собой. |
| Переносимость | Один и тот же контейнер работает одинаково на любой ОС — Windows, Linux или macOS. |
| Воспроизводимость | Окружение описывается одним файлом-конфигом, поэтому результат всегда один и тот же: фраза «у меня работает» больше не проблема. |
| Быстрый старт | Контейнер запускается за секунды и потребляет заметно меньше ресурсов, чем виртуальная машина. |
| Чистота системы | Контейнер легко удалить — после него не остаётся мусора, лишних пакетов и «висящих» сервисов на вашем компьютере. |
| Лёгкий обмен | Готовый образ или файл `docker-compose.yml` можно отправить коллеге, и он запустит ту же среду у себя одной командой. |

## Порядок запуска блокнотов Jupyter из командной строки в контейнерах Docker

Первым делом должен быть установлен сам [Docker][1].

Далее в любом удобном терминале (будь то _Linux_, _WSL_ или _PowerShell_) переходим в корневую рабочую директорию проекта. Все дальнейшие команды выполняются отсюда.

### 1. Запустить веб-сервер Jupyter Notebook (или Jupyter Lab)

_Jupyter_ представляет собой веб-приложение, в котором сначала нужно поднять веб-сервер (локальный), а после в браузере перейти по определенному адресу URL.

Сначала необходимо запустить среду _Docker_

**Вариант 1.** Запуск через _Docker Compose_

```bash
docker compose up
```

Если команда выполняется впервые, _Docker_ начнет собирать нужный контейнер из `Dockerfile`

**Вариант 2**. Запуск через _Docker_
Если контейнера еще нет, сначала его нужно собрать из заготовки, вся информация уже прописана в `Dockerfile`, нужно единожды ввести команду:

```bash
docker build -t myjupyter/scipy-notebook .
```

Далее всякий раз, когда нужно поднять веб-сервер Jupyter, запускать команду ниже:

```bash
docker run --rm -p 8888:8888 -v .:/home/jovyan myjupyter/scipy-notebook jupyter notebook
```

> [!NOTE]
> Оба варианта идентичны, второй вариант более гибок для дальнейшей кастомизации.

### 2. Открыть веб-приложение в браузере

Всякий раз приложение _Jupyter_ генерирует разный token авторизации, поэтому в логах нужно отыскать полный URL, который далее вводится в стоку адреса веб-браузера.

> [!NOTE]
> В локальной среде (без контейнеров) в том числе _Conda_ ([Miniconda][2], Anaconda) веб-приложение _Jupyter_ автоматически вызывает браузер по-умолчанию и передает ему нужную строку URL, искать в логах ничего не требуется. В контейнерных окружениях это не работает.

Фрагмент вывода логов в терминале ниже:

```text
...
webapp-1  | [C 2026-10-31 18:02:48.770 ServerApp] 
webapp-1  |     
webapp-1  |     To access the server, open this file in a browser:
webapp-1  |         file:///home/jovyan/.local/share/jupyter/runtime/jpserver-7-open.html
webapp-1  |     Or copy and paste one of these URLs:
webapp-1  |         http://localhost:8888/tree?token=bff3bba2ca22e842a7b9ca7205e6e22b95836def16fb2ba4
webapp-1  |         http://127.0.0.1:8888/tree?token=bff3bba2ca22e842a7b9ca7205e6e22b95836def16fb2ba4
webapp-1  | [I 2026-10-31 18:02:48.787 ServerApp] Skipped non-installed server(s): basedpyright, bash-language-server, dockerfile-language-server-nodejs, javascript-typescript-langserver, jedi-language-server, julia-language-server, pyrefly, pyright, python-language-server, python-lsp-server, r-languageserver, sql-language-server, texlab, typescript-language-server, unified-language-server, vscode-css-languageserver-bin, vscode-html-languageserver-bin, vscode-json-languageserver-bin, yaml-language-server
```

В этом фрагменте искомая гиперссылка (URL):
```http://localhost:8888/tree?token=bff3bba2ca22e842a7b9ca7205e6e22b95836def16fb2ba4```

Завершить работу веб-приложения _Jupyter_ можно одним из способов:

* В терминале дважды нажать сочетание <kbd>Ctrl</kbd>+<kbd>C</kbd>
* В интерфейсе самого _Jupyter_ выбрать пункт меню `File->Shut Down`

* * *

[Запуск блокнотов в окружении Miniconda][2]

[1]: https://www.docker.com/products/docker-desktop/ "Docker"
[2]: Запуск-блокнотов-в-окружении-Miniconda.md "Запуск в Miniconda"
