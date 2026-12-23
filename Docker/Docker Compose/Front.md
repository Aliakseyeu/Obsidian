[[Docker]]
[[Docker Compose]]

```yaml
services:    
  front:  
    build:  
      context: .  
      dockerfile: docker/Dockerfile  
    container_name: front  
    working_dir: /app  
    ports:  
      - "5174:5173"  
    volumes:  
      - .:/app  
      - react_node_modules:/app/node_modules  
    command: sh -c "npm run start -- --host 0.0.0.0"  
    stdin_open: true  
    tty: true  
  
volumes:  
  react_node_modules:
```

serices - список контейнеров
front - имя сервиса в докере, который запускается командой docker compose up front

[[Docker/Docker Compose/Build|Build]]
[[Container Name]]
[[Working Dir]]
[[Ports]]
[[Volumes]]
[[Command]]
[[Stdin Open & TTY]]
