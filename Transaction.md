### **Определение**
Transaction - операция со счетом (платеж или пополнение)

### **Структура**
* int Id - уникальный ID
* string Description - описание платежа
* decimal Money - сумма платежа или пополнения
* int Account_id - ссылка на Account
* int Category_id - ссылка на [Category](https://github.com/xDAndrew/MyHomeBuh/wiki/Category)

### **Пример**
* int Id = 123
* string Description - "Купил еды"
* decimal Money - 53.2
* int Account_id - 22
* int Category_id - 33
