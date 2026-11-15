![Python only](https://img.shields.io/badge/Python-wiki-blue?logo=python)

Для разработки блокнотов рекомендуется использовать IDE **VS Code**. Данная среда удобна для изменений и разработки новых блокнотов и скриптов _Python_. В зависимости от среды выполнения блокнотов от удобства существует несколько способов.

Для начала рекомендуется установить необходимые расширения для самой IDE и немного её настроить.

## Установка рекомендуемых расширений и настройка VS Code (не для docker)

> [!NOTE]
> Если разработка планируется в _Docker_ с расширением [Dev Containers](https://containers.dev/) (_ms-vscode-remote.remote-containers_), то ничего вручную устанавливать не нужно, все рекомендуемые расширения и настройки подтянуться из дирректории `.devcontainer`. Подробнее об этом <!-- TODO: Добавить ссылку как развернуть Docker и dev.container -->

1. Установить рекомендуемые расширения вручную можно следующим образом. Сначала нужно открыть файл `.devcontainer/devcontainer.json` и найти перечень рекомендуемых расширений (пример ниже):

    ```json
            "vscode": {
                "extensions": [
                    "ms-python.python",
                    "ms-python.vscode-pylance",
                    "ms-toolsai.jupyter",
                    "ms-python.autopep8",
                    "mads-hartmann.bash-ide-vscode",
                    "yzhang.markdown-all-in-one",
                    "streetsidesoftware.code-spell-checker-russian"
                ],
    ```

    и по очереди копировать каждое имя расширения вручную и вставлять в строку поиска маркетплейса _VS Code_ и устранавливать.

2. Далее рекомендуется настроить среду разработки, немного настроек для удобства перечислены в том же файле `.devcontainer/devcontainer.json`.

## Вариант с виртуальной средой Python (.venv)

Вариант очень простой, работет без каких-либо контейнеров и Conda, а только средствами Python.
Для создания среды в VS соde нужно вызвать команду `Python: Create Environment...`
<https://github.com/openai/openai-cookbook/blob/main/AGENTS.md>
