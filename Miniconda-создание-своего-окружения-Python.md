![Python only](https://img.shields.io/badge/Python-wiki-blue?logo=python)

Виртуальное окружение [Miniconda][1] - это изолированная среда для [Python][2],  [IPython][4] проектов, в том числе [блокноты Jupyter][3], которая позволяет управлять зависимостями и версиями пакетов отдельно локальнеой установки _Python_ и делает её переносимой (portable). Это особенно полезно для избежания конфликтов между разными проектами, требующими разных версий одних и тех же библиотек.

## 1. Установка Miniconda

Установите [Miniconda с официального сайта][1]. На официальном сайте подробно описано, как это делается. 

По результату установки в _Windows_ в меню пуск появятся ярлыки `Anaconda PowerShell Prompt` и `Anaconda Prompt`, **запускать** можно любой из вариантов.

> [!IMPORTANT]
> Разделы ниже справочные, необязательны для данного проекта!


## 2. Создание виртуального окружения Python (опционально)

1. Открой терминал в рабочей директории проекта и введите команду создания окружения, а следом команду для установки требуемых пакетов

    ```bash
    conda env create --name <my-env-name> [-p <path>]
    ```

    или вариант сразу с перечнем устанавливаемых пакетов

    ```bash
    conda env create --name <my-env-name> [--copy --yes] python[=3.12] numpy scipy matplotlib pandas
    ```

    > [!NOTE]
    > - Ключ `-p <path>` создает окружение в конкретной директории
    >
    > - Опция `--no-default-packages` отменяет установку пакетов по-умолчанию

2. Окружений может быть создано несколько, требуется выделить какое-то одно, с которым планируется работать

    ```bash
    conda activate <my-env-name>
    ```

    >[!NOTE]
    > Для деактивации требуется ввести команду `conda deactivate`.

> [!TIP]
> Виртуальное окружение с установленными пакетами можно сразу создать с помощью файла `environment.yml`, подробности см. в официальной документации [Conda][1]
>
> Вывести список всех созданных окружений можно командой
> ```bash
> conda env list
> ```

## 3. Установка дополнительных пакетов (опционально)

1. Установка через `сonda`
    Установка дополнительных пакетов дополнительные пакеты в Conda, устанавливаются в текущее активное окружение

    ```bash
    conda install [--copy --yes] numpy scipy [conda-forge::]jupyterlab [conda-forge::]notebook
    ```
    
    спецификатор `conda-forge::` загружает более свежие пакеты из другого источника или в какое-то другое конкретное:

    ```bash
    conda install --name <my-env-name> numpy scipy matplotlib [conda-forge::]jupyterlab [conda-forge::]notebook
    ```

    > [!NOTE]
    > - Ключ `--copy` устанавливает пакеты в само окружение, делая его переносимым (portable) иначе пакеты будут установлены в поддиректорию самой программы.
    >
    > - Ключ `--yes` соглашается с запросами в процессе установки.

2. Установка через утилиту `pip`
    При данном способе размер занимаемого дискового пространства меньше

    ```bash
    pip --no-cache-dir install numpy scipy matplotlib jupyterlab notebook voila
    ```

Устанавливайте необходимые пакеты командой `conda install имя-пакета` (или `pip install имя-пакета`). Чтобы выйти из окружения, выполните `conda deactivate`.

> [!TIP]
> На странице [Conda Cheatsheet][5] шпаргалка основных часто употребимых команд терминала.


[1]: https://docs.conda.io/en/latest/ "Conda.io official page"
[2]: https://www.python.org/ "Python Official Website"
[3]: https://jupyter.org/ "Блокноты Jupyter official website"
[4]: https://ipython.org/ "IPython Official Website"
[5]: https://docs.conda.io/projects/conda/en/stable/user-guide/cheatsheet.html "Conda Cheatsheet"