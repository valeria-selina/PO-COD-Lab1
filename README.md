# PO-COD-Lab1

Лабораторные работы по дисциплине «Программное обеспечение центров обработки данных».

Выполнила Селина В. В., группа ИКПИ-33.

## ЛР № 1. Система управления версиями Git. Сервис GitHub

Цель работы — освоить локальную историю Git, синхронизацию с GitHub и работу с ветками. Практический файл этой работы — `README.md`.

В рабочей копии `git status --short` показывает состояние файла. Новый файл отображается с `??`, после `git add README.md` — с `A` в первом столбце, а правка отслеживаемого файла до индексации — с `M` во втором столбце. После коммита `git status --short` выводит пустой результат, если других изменений в рабочей копии нет.

```bash
git clone https://github.com/valeria-selina/PO-COD-Lab1.git
cd PO-COD-Lab1
git status --short
git remote -v
git log --oneline --graph --all
```

Для отдельного изменения README в отчёте использовалась ветка `feature-readme`. После редактирования файл индексируется командой `git add README.md` и фиксируется командой `git commit`. Затем изменения можно объединить с основной веткой командой `git merge feature-readme`. Для синхронизации с GitHub используются `git pull --ff-only` и `git push`.

### Как проверить ветку на GitHub

Основная ветка репозитория называется `main`. Чтобы увидеть коммиты ветки `feature-readme` и сравнить её правку README с `main`, выполните в локальной копии:

```bash
git fetch origin
git log --oneline origin/main..origin/feature-readme
git diff origin/main...origin/feature-readme -- README.md
```

## ЛР № 2. Совместная работа в GitHub

[Цель, учебный README и порядок работы с Pull Request](lab2/README.md).
