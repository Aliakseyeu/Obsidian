[[Docker]]
[[Docker Compose]]

```yaml
services:    
  front:  
    container_name: front  
```

задаёт конкретное имя контейнера через которое можно обратиться внутрь контейнера например docker exec -it front sh