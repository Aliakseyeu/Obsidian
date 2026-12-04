#php 

[[PHP]]
[[Laravel]]
[[Artisan]]

```php
if (!$this->confirm("Удалить?")) {  
    $this->info('Операция отменена.');  
    
    return self::SUCCESS;  
}
```