#git #bash 

[[Git]]
[[Bash]]

```bash
git restore --source=feature/my-branch -- App/Services/Example.php
```

Копирует файл из указанной ветки в текущую и не добавляет в индекс

Если вылетает ошибка 
error: pathspec 'App/Services/Example.php' did not match any file(s) known to git
Значит, вероятнее всего неверно указан путь или файл не отслеживается. Можно проверить регистр. Узнать путь к файлу можно с помощью [[ls-files]] или [[ls-tree]]


