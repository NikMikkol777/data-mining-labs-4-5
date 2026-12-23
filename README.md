# Интеллектуальный анализ данных · лабораторные работы №4 и №5

| Работа | Данные | Задача |
| --- | --- | --- |
| [№4. Ассоциативные правила](notebooks/04_association_rules.ipynb) | Bank Marketing | Поиск частых наборов и правил с помощью Apriori и FP-Growth |
| [№5. Анализ последовательностей](notebooks/05_sequence_analysis.ipynb) | Online Retail | Поиск последовательностей покупок, сравнение AprioriAll и PrefixSpan, прогноз следующего товара |

Таблицы, графики и выводы уже сохранены в ноутбуках. Для повторного запуска используйте Python 3.12 и Java 25. Установите зависимости командой `python -m pip install jupyterlab pandas numpy matplotlib networkx openpyxl`, запустите `jupyter lab` из корня репозитория и откройте нужный ноутбук. Для запуска SPMF команда `java` должна быть доступна в PATH.

Банковская выборка — [UCI Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing). Источник британских чеков — [UCI Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail). Преобразование исходных покупок в приложенный CSV описано в №5. Для сравнения алгоритмов используется [SPMF 2.68](https://github.com/philfv9/spmf-software/releases/tag/2.68).
