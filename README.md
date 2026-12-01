# OOP
# Практическая работа: Перегрузка операторов в ООП (Задание 2)

## Условие задачи

1. **Класс «Товар»** содержит следующие закрытые поля:
   - название товара;
   - название магазина, в котором продается товар;
   - стоимость товара в рублях.

2. **Класс «Склад»** содержит закрытый массив товаров.

3. **Обеспечить следующие возможности:**
   - вывод информации о товаре по номеру с помощью индекса;
   - вывод информации о товаре, название которого введено с клавиатуры;
   - сортировку товаров по названию магазина, по наименованию и по цене;
   - перегруженную операцию сложения товаров (`+`), выполняющую сложение их цен.

---

## Реализация на Python

```python
class Product:
    """Класс «Товар» с закрытыми полями и перегрузкой оператора сложения."""

    def __init__(self, name: str, store: str, price: float):
        self.__name = name
        self.__store = store
        self.__price = price

    # Геттеры для доступа к закрытым полям
    @property
    def name(self) -> str:
        return self.__name

    @property
    def store(self) -> str:
        return self.__store

    @property
    def price(self) -> float:
        return self.__price

    def __add__(self, other):
        """Перегрузка оператора + для сложения цен двух товаров."""
        if isinstance(other, Product):
            return self.__price + other.__price
        if isinstance(other, (int, float)):
            return self.__price + other
        return NotImplemented

    def __radd__(self, other):
        """Позволяет использовать встроенную функцию sum() для списка товаров."""
        if isinstance(other, (int, float)):
            return self.__price + other
        return NotImplemented

    def __str__(self) -> str:
        return f"Товар: '{self.__name}' | Магазин: '{self.__store}' | Цена: {self.__price:.2f} руб."


class Warehouse:
    """Класс «Склад», содержащий закрытый массив товаров."""

    def __init__(self, products=None):
        self.__products = list(products) if products is not None else []

    def add_product(self, product: Product):
        """Добавление товара на склад."""
        if isinstance(product, Product):
            self.__products.append(product)
        else:
            raise TypeError("Можно добавлять только объекты класса Product.")

    def __getitem__(self, index: int) -> Product:
        """Вывод/получение информации о товаре по номеру с помощью индекса."""
        return self.__products[index]

    def __len__(self) -> int:
        return len(self.__products)

    def find_by_name(self, name: str):
        """Поиск и вывод информации о товаре по названию."""
        found = [p for p in self.__products if p.name.lower() == name.lower()]
        if found:
            for item in found:
                print(item)
        else:
            print(f"Товар с названием '{name}' не найден на складе.")

    def sort_by_store(self):
        """Сортировка товаров по названию магазина."""
        self.__products.sort(key=lambda p: p.store.lower())

    def sort_by_name(self):
        """Сортировка товаров по наименованию."""
        self.__products.sort(key=lambda p: p.name.lower())

    def sort_by_price(self):
        """Сортировка товаров по цене."""
        self.__products.sort(key=lambda p: p.price)

    def show_all(self):
        """Вывод всех товаров на складе."""
        if not self.__products:
            print("Склад пуст.")
        for i, product in enumerate(self.__products):
            print(f"[{i}] {product}")


if __name__ == "__main__":
    # Создаем склад и добавляем товары
    warehouse = Warehouse([
        Product("Ноутбук", "DNS", 65000),
        Product("Смартфон", "М.Видео", 42000),
        Product("Наушники", "DNS", 5500),
        Product("Клавиатура", "Ситилинк", 3200),
    ])

    print("--- Все товары на складе ---")
    warehouse.show_all()

    # 1. Вывод информации о товаре по индексу
    print("\n--- Товар по индексу 1 ---")
    try:
        print(warehouse[1])
    except IndexError:
        print("Товара с таким индексом не существует.")

    # 2. Вывод информации о товаре, название которого введено с клавиатуры
    print("\n--- Поиск товара по названию ---")
    search_name = input("Введите название товара для поиска: ")
    warehouse.find_by_name(search_name)

    # 3. Сортировки
    print("\n--- Сортировка по названию магазина ---")
    warehouse.sort_by_store()
    warehouse.show_all()

    print("\n--- Сортировка по наименованию ---")
    warehouse.sort_by_name()
    warehouse.show_all()

    print("\n--- Сортировка по цене ---")
    warehouse.sort_by_price()
    warehouse.show_all()

    # 4. Перегруженная операция сложения товаров
    print("\n--- Сложение цен двух товаров ---")
    p1 = warehouse[0]
    p2 = warehouse[1]
    total_price = p1 + p2
    print(f"Сумма цен '{p1.name}' и '{p2.name}': {total_price:.2f} руб.")
```

---

## Как запустить

1. Сохраните код Python в файл, например `main.py`.
2. Запустите его через терминал:
   ```bash
   python main.py
   ```