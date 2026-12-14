#linux  #bash 

[[Linux]]
[[Bash]]
[[Text]]

Эта команда найдет найдет строки с двумя вхождениями и подсветит вхождения

```bash
grep -iE --color=always 'some_text' access.log | grep -E --color=always 'another'
```

[[Color]]
[[i]] 
[[Linux/Flags/E]]

Можно в вывод добавить строки до и после с помощью [[ABC]]
Можно найти определённое количество вхождений с помощью [[MaxCount]]