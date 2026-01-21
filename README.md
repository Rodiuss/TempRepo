# Тестовое задание

## Извлечение доменного имени из URL

> Необходимо написать функцию, которая при задании URL адреса в виде строки анализирует
только доменное имя и возвращает его в виде строки. Пример вывода функции:
> ```python
> url = "http://github.com/carbonfive/raygun" -> domain name = "github"
> url = "http://www.zombie-bites.com"         -> domain name = "zombie-bites"
> url = "https://www.cnet.com"                -> domain name = "cnet"
> ```

### Ответ

```python
def extract_domain_name(url: str):
    if "://" in url:
        url = url.split("://")[1]
    if url.startswith("www."):
        url = url[4:]
    domain_part = url.split("/")[0]
    parts = domain_part.split(".")
    return parts[0] if parts[0] else parts[1]

print(extract_domain_name("http://github.com/carbonfive/raygun"))
print(extract_domain_name("http://www.zombie-bites.com"))
print(extract_domain_name("https://www.cnet.com"))
```

## Перемещение нулей в массиве

> Необходимо написать функцию, которая берет массив и перемещает все нули в конец,
сохраняя порядок остальных элементов. Пример вывода функции:
> ```python
> move_zeros([1, 0, 1, 2, 0, 1, 3]) # returns [1, 1, 2, 1, 3, 0, 0]
> ```

### Ответ

```python
def move_zeros(lst):
    non_zeros = [x for x in lst if x != 0]
    zeros_count = len(lst) - len(non_zeros)
    return non_zeros + [0] * zeros_count

print(move_zeros([1, 0, 1, 2, 0, 1, 3]))
```

## Генератор хэштегов

> Команда маркетинга тратит слишком много времени на ввод хэштегов. Давайте поможем им
с помощью нашего собственного генератора хэштегов!
> Вот в чем дело:
>
> - Оно должно начинаться с хэштега (#).
> - Во всех словах первая буква должна быть заглавной.
> - Если конечный результат длиннее 140 символов, он должен возвращать
значение false.
> - Если входные данные или результат являются пустой строкой, они должны
возвращать значение false.

### Ответ

```python
def generate_hashtag(s: str):
    s = s.strip()
    if not s:
        return False
    
    words = [word.capitalize() for word in s.split() if word]
    hashtag = "#" + "".join(words)
    
    if len(hashtag) > 140:
        return False
    
    return hashtag

print(generate_hashtag("Hello there thanks for trying my Kata"))
print(generate_hashtag("Hello World "))
print(generate_hashtag(" "))
```
