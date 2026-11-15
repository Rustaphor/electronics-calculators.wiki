![Python only](https://img.shields.io/badge/Python-wiki-blue?logo=python)

Виртуальное окружение [Miniconda][1] - это изолированная среда для [Python][2], [IPython][4] проектов, в том числе [блокноты Jupyter][3], которая позволяет управлять зависимостями и версиями пакетов отдельно локальнеой установки _Python_ и делает её переносимой (portable). Это особенно полезно для избежания конфликтов между разными проектами, требующими разных версий одних и тех же библиотек.

## 1. Установка Miniconda

Установите [Miniconda с официального сайта][1]. На официальном сайте подробно описано, как это делается. 

По результату установки в _Windows_ в меню пуск появятся ярлыки `Anaconda PowerShell Prompt` и `Anaconda Prompt`, **запускать** можно любой из вариантов.


## 2. Создание виртуального окружения для калькуляторов

Откройте терминал среды `Miniconda`, выполните команды ниже:

```bash
conda env create --name electro-calcs --yes --file ./.devcontainer/environment.yml
conda activate electro-calcs
```

## 3. Запуск блокнотов Jupyter

Выполните команду в той же консоли.

```bash
jupyter notebook
```

или `jupyter lab`

По результату должен автоматически открыться веб-браузер по-умолчанию со страничкой главного интерфейса _Jupyter_.

Завершить работу веб-приложения _Jupyter_ можно одним из способов:

* В терминале дважды нажать сочетание <kbd>Ctrl</kbd>+<kbd>C</kbd>
* В интерфейсе самого _Jupyter_ выбрать пункт меню `File->Shut Down`


* * *

[Запуск блокнотов в окружении Docker](Запуск-блокнотов-в-контейнерах-Docker.md)



[1]: https://docs.conda.io/en/latest/ "Conda.io official page"
[2]: https://www.python.org/ "Python Official Website"
[3]: https://jupyter.org/ "Блокноты Jupyter official website"
[4]: https://ipython.org/ "IPython official website"
