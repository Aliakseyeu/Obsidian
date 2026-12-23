[[Docker]]
[[Docker Compose]]

```yaml
services:    
  front:  
    build:  
      context: .  
      dockerfile: docker/Dockerfile
```

build указывает как собрать образ

context указывает директорию от которой будут идти пути при сборке, например COPY package.json package-lock.json ./ будет искать файлы именно начиная от этой директории

dockerfile указывает путь к докерфайлу