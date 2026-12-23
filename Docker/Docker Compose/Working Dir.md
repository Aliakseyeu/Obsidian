[[Docker]]
[[Docker Compose]]

```yaml
services:    
  front:  
    working_dir: /app
```

Указывает рабочую директорию внутри контейнера.

Все команды по умолчанию будут выполняться из /app

Примерно аналог cd /app