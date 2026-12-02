#linux #bash 

[[Linux]]
[[Bash]]

```bash
rsync -avz Загрузки/my_file.json my_username@ip_address:/var/www/storage/app/imports
```

Если нужно указать порт нужно добавить флаг -e с настройкой

```php
rsync -avz -e "ssh -p 2222" file user@server:/path/
```

---

Для скачивания необходимо пути поменять местами