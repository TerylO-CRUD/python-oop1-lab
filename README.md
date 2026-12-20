 Python OOP Lab: Book and Coffee

A small Python project that models two items sold in a bookstore: a book and a coffee.

## Features

### Book
- Has a `title` and a `page_count`
- `page_count` must be an integer, otherwise it prints "page_count must be an integer"
- `turn_page()` prints "Flipping the page...wow, you read fast!"

### Coffee
- Has a `size` and a `price`
- `size` must be Small, Medium, or Large, otherwise it prints an error message
- `tip()` prints a thank-you message and adds 1 to the price

## Setup

```bash
pipenv install
pipenv shell
pytest
```

## Example

```python
from lib.book import Book
from lib.coffee import Coffee

book = Book("And Then There Were None", 272)
book.turn_page()

coffee = Coffee("Large", 3.50)
coffee.tip()
print(coffee.price)  # 4.5
```
