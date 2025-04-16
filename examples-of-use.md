# Работа с уникальными элементами
```bash
var shoppingCart = new List<string> { "apple", "milk" };

// Добавляем только уникальные элементы
ListOperations.AddUnique(shoppingCart, "bread"); // true - добавлен
ListOperations.AddUnique(shoppingCart, "apple"); // false - уже есть
```