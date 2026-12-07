[[PHP]]
[[Laravel]]
[[Test]]

```php
Http::fake([
    'api.example.com/*' => Http::sequence()
        ->push(['data' => 'Первый ответ'], 200)
        ->push(['data' => 'Второй ответ'], 200)
        ->whenEmpty(Http::response(['data' => 'Ответ по умолчанию'], 200)), // Больше не будет исключения
]);
```

Таким образом моно обработать последовательные запросы, если нам нужны разные ответы

Если вылетает ошибка OutOfBoundsException: A request was made, but the response sequence is empty - это значит что запросов было сделано больше чем описано в последовательности. Необходимо вызвать метод whenEmpty