# Практическая последовательность Git для лабы 9

Методичка предполагает исходную историю из лабы 8 (`spell.py`). В этом отдельном проекте Python-задание сделано самостоятельно; ниже — безопасный сценарий для демонстрации требуемых Git-команд.

```bash
# Сначала убедитесь, что изменения сохранены.
git status
git add .
git commit -m "Подготовка к лабе 9"

# Stash: временно убрать незакоммиченные изменения.
# Для демонстрации измените комментарий в main.py, не коммитьте:
git stash
git stash list
git stash pop
git add main.py
git commit -m "Проверил восстановление stash"

# Rebase в личной ветке.
git checkout -b feature_rebase
# внесите отдельное изменение и закоммитьте его
git add main.py
git commit -m "Изменение в feature_rebase"
git checkout main
# внесите другое изменение в main.py и закоммитьте его
git add main.py
git commit -m "Изменение в main"
git checkout feature_rebase
git rebase main
git checkout main
git merge feature_rebase

# Версия проекта.
git tag -a v1.0 -m "Первая версия проекта после rebase"
git push origin main
git push origin v1.0

# Синхронизация: после отдельного коммита README на GitHub:
git fetch
git status
git pull
```

`git rebase` выполняйте только в собственной рабочей ветке, не переписывая общую историю команды. Если вы не создавали удалённый коммит README, `fetch`/`pull` могут не показать новых изменений.
