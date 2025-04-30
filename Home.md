# UwU Task Manager
## 1. Техническая часть приложения.
### 1.1 Используемые технологии.
Для реализации работы веб-приложения был использован фреймворк [Tauri](https://tauri.app/).
DLL написанная на C++ осуществляет работу с процессами. Использует только стандартные библиотеки:

![Используемые библиотеки](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/libs.png)

API написанный на Rust с помощью libloading использует функции из DLL. Фронтенд приложения написанный на HTML, CSS и Ts преображает полученные данные в читаемый вид.
Также принцип работы приложения может быть представлен в виде UML диаграммы:

![UML диаграмма](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/UML.png)

### 1.2 Интерфейс.
Интерфейс приложения написан на HTML, CSS и TypeScript. Есть только одна страница:

![Интерфейс приложения](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/interface.png)

Данные обновляются асинхронно.
Все кнопки прекрасно работают и принцип их работы описан в [юзер гайде](https://github.com/infgotoinf/UwU-Task-Manager/tree/main).
## 2. Нагрузка и потребление приложения.

![Приложение в диспетчере задач](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/usage.png)

WebView2 съедает порядка 200+мб оперативки, тогда как само приложение меньше десяти. В среднем получается в районе 240мб оперативки. Нагрузка на процессор в среднем меньше 1%.

## 3. Функции DLL и их тестирование.
### 3.1 Вывод информации о процессах.
Функция вывода информации о процессах не принимает никаких аргументов и возвращает const char* с PID, именем, потреблением памяти, нагрузкой на процессор и нагрузкой на графическую карту каждого процесса в формате, который удобно распарсить:

![Extern C](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/pp3.png)

Реализована следующим образом:

![Extern C](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/pp11.png)
![Extern C](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/pp22.png)

Тест:

![Test1](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/test1.png)

Вывод:

![Test1 Output](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/test1o.png)

### 3.2 Завершение процесса.
Функция завершения процесса принимает PID процесса и возвращает true - если он завершён или false - если возникла какая-то ошибка:

![Test1 Output](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/kp2.png)

Реализована следующим образом:

![Test1 Output](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/kp1.png)

Тест:

![Test1](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/test2.png)

Результат:

![Test1 Output](https://github.com/infgotoinf/UwU-Task-Manager/blob/main/wiki/test2o.png)

(Фотошоп был убит)