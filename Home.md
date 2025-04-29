# UwU Task Manager
## 1. Техническая часть приложения.
### 1.1 Используемые технологии.
Для реализации работы веб-приложения был использован фреймворк [Tauri](https://tauri.app/).
DLL написанная на C++ осуществляет работу с процессами. Использует только стандартные библиотеки:

![Используемые библиотеки](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/libs.png)

API написанный на Rust с помощью libloading использует функции из DLL. Фронтенд приложения написанный на HTML, CSS и Ts преображает полученные данные в читаемый вид.
### 1.2 Интерфейс.
Интерфейс приложения написан на HTML, CSS и TypeScript:

![Интерфейс приложения](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/interface.png)

Данные обновляются асинхронно.
Все кнопки прекрасно работают и принцип из работы описан в [юзер гайде](https://github.com/infgotoinf/UwU-Task-Manager/tree/main).
## 2. Функции DLL и их тестирование.
### 2.1 Вывод информации о процессах.
Функция вывода информации о процессах не принимает никаких аргументов и возвращает const char* с PID, именем, потреблением памяти, нагрузкой на процессор и нагрузкой на графическую карту каждого процесса в формате, который удобно распарсить:

![Extern C](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/pp3.png)

Реализована следующим образом:

![Extern C](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/pp1.png)
![Extern C](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/pp2.png)

Тест:

![Test1](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/test1.png)

Вывод:

![Test1 Output](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/test1o.png)

### 2.2 Завершение процесса.
Функция завершения процесса принимает PID процесса и возвращает true - если он завершён или false - если возникла какая-то ошибка:

![Test1 Output](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/kp2.png)

Реализована следующим образом:

![Test1 Output](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/kp1.png)

Тест:

![Test1](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/test2.png)

Результат:

![Test1 Output](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/test2o.png)

(Фотошоп был убит)
##3. Анализ продукта с точки зрения потребителя.
С точки зрения потребителя продукт неудобен в использовании и требует доработки в виде его реализации как полноценного приложения без зависимостей. Продукт не очень удобен для ведения и анализа статистики информации о процессах. Интерфейс сырой, недоделанный, нет тёмной темы. Но продукт своего рода сайт, у чего есть свои плюсы. Он может давать актуальную информацию о процессах асинхронно.