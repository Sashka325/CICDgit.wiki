# Работа с уникальными элементами
```bash
var shoppingCart = new List<string> { "apple", "milk" };

// Добавляем только уникальные элементы
ListOperations.AddUnique(shoppingCart, "bread"); // true - добавлен
ListOperations.AddUnique(shoppingCart, "apple"); // false - уже есть
```
# Очистка списка от дубликатов
```bash
var grades = new List<int> { 5, 3, 5, 4, 3, 5 };
var uniqueGrades = ListOperations.GetDistinct(grades);
// uniqueGrades = [5, 3, 4]
```
# Удаление элементов
```bash
var logs = new List<string> { "error", "info", "error", "debug" };
int removed = ListOperations.RemoveAllOccurrences(logs, "error");
// removed = 2, logs = ["info", "debug"]
```
# Поиск в списке
```bash
var temperatures = new List<double> { 23.5, 25.1, 18.7, 21.3 };
int warmIndex = ListOperations.FindIndex(temperatures, t => t > 24.0);
// warmIndex = 1 (25.1)
```
# Комбинирование методов
```bash
var data = new List<string> { "a", "b", "a", "c", "b" };

// Получаем уникальные элементы и находим индекс "c"
var distinctData = ListOperations.GetDistinct(data);
int index = ListOperations.FindIndex(distinctData, x => x == "c");
// index = 2
```



