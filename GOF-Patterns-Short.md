# Generating
Породжувальні патерни проектування

| Pattern name   <img width=180/>        |   <img width=230/>       | Description                                  |
| -------------------------------------- | ------------------------ | -------------------------------------------- |
| **Factory Method** <br> Фабричний метод  | ![](https://refactoring.guru/images/patterns/cards/factory-method-mini.png)     | Визначає загальний інтерфейс для створення об'єктів у суперкласі, дозволяючи підкласам змінювати тип створюваних об'єктів.     |
| **Abstract Factory** <br> Абстрактна фабрика  | ![](https://refactoring.guru/images/patterns/cards/abstract-factory-mini.png)     | Дає змогу створювати сімейства пов’язаних об’єктів, не прив’язуючись до конкретних класів створюваних об’єктів.     |
| **Builder** <br> Будівельник  | ![](https://refactoring.guru/images/patterns/cards/builder-mini.png)     | Дає змогу створювати складні об'єкти крок за кроком. Будівельник дає можливість використовувати один і той самий код будівництва для отримання різних відображень об'єктів.     |
| **Prototype** <br> Прототип  | ![](https://refactoring.guru/images/patterns/cards/prototype-mini.png)     | Дає змогу копіювати об'єкти, не вдаючись у подробиці їхньої реалізації.     |
| **Singleton** <br> Одинак  | ![](https://refactoring.guru/images/patterns/cards/singleton-mini.png)     | Гарантує, що клас має лише один екземпляр, та надає глобальну точку доступу до нього.     |



# Structura
Структурні патерни проектування

| Pattern name   <img width=180/>        |   <img width=230/>       | Description                                  |
| -------------------------------------- | ------------------------ | -------------------------------------------- |
| **Adapter** <br> Адаптер  | ![](https://refactoring.guru/images/patterns/cards/adapter-mini.png)     | Дає змогу об’єктам із несумісними інтерфейсами працювати разом.     |
| **Bridge** <br> Міст  | ![](https://refactoring.guru/images/patterns/cards/bridge-mini.png)     | Розділяє один або кілька класів на дві окремі ієрархії — абстракцію та реалізацію, дозволяючи змінювати код в одній гілці класів, незалежно від іншої.     |
| **Composite** <br> Компонувальник  | ![](https://refactoring.guru/images/patterns/cards/composite-mini.png)     | Дає змогу згрупувати декілька об'єктів у деревоподібну структуру, а потім працювати з нею так, ніби це одиничний об'єкт.     |
| **Decorator** <br> Декоратор  | ![](https://refactoring.guru/images/patterns/cards/decorator-mini.png)     | Дає змогу динамічно додавати об'єктам нову функціональність, загортаючи їх у корисні «обгортки».     |
| **Facade** <br> Фасад  | ![](https://refactoring.guru/images/patterns/cards/facade-mini.png)     | Надає простий інтерфейс до складної системи класів, бібліотеки або фреймворку.     |
| **Flyweight** <br> Легковаговик  | ![](https://refactoring.guru/images/patterns/cards/flyweight-mini.png)     | Дає змогу вмістити більшу кількість об'єктів у відведеній оперативній пам'яті. Легковаговик заощаджує пам'ять, розподіляючи спільний стан об'єктів між собою, замість зберігання однакових даних у кожному об'єкті.     |
| **Proxy** <br> Замісник  | ![](https://refactoring.guru/images/patterns/cards/proxy-mini.png)     | Дає змогу підставляти замість реальних об'єктів спеціальні об'єкти-замінники. Ці об'єкти перехоплюють виклики до оригінального об'єкта, дозволяючи зробити щось      |




# Behavioral
Поведінкові патерни проектування

| Pattern name   <img width=180/>        |   <img width=230/>       | Description                                  |
| -------------------------------------- | ------------------------ | -------------------------------------------- |
| **Chain of Responsibility** <br> Ланцюжок обов'язків       | ![](https://refactoring.guru/images/patterns/cards/chain-of-responsibility-mini.png)     | Дає змогу передавати запити послідовно ланцюжком обробників. Кожен наступний обробник вирішує, чи може він обробити запит сам і чи варто передавати запит далі ланцюжком.     |
| **Command** <br> Команда  | ![](https://refactoring.guru/images/patterns/cards/command-mini.png)     | Перетворює запити на об'єкти, дозволяючи передавати їх як аргументи під час виклику методів, ставити запити в чергу, логувати їх, а також підтримувати скасування операцій.     |
| **Iterator** <br> Ітератор  | ![](https://refactoring.guru/images/patterns/cards/iterator-mini.png)     | Дає змогу послідовно обходити елементи складових об'єктів, не розкриваючи їхньої внутрішньої організації.     |
| **Mediator** <br> Посередник  | ![](https://refactoring.guru/images/patterns/cards/mediator-mini.png)     | Дає змогу зменшити зв'язаність великої кількості класів між собою, завдяки переміщенню цих зв'язків до одного класу-посередника.     |
| **Memento** <br> Знімок  | ![](https://refactoring.guru/images/patterns/cards/memento-mini.png)     | Дає змогу зберігати та відновлювати минулий стан об'єктів, не розкриваючи подробиць їхньої реалізації.     |
| **Observer** <br> Спостерігач  | ![](https://refactoring.guru/images/patterns/cards/observer-mini.png)     | Створює механізм підписки, що дає змогу одним об’єктам стежити й реагувати на події, які відбуваються в інших об’єктах.     |
| **State** <br> Стан  | ![](https://refactoring.guru/images/patterns/cards/state-mini.png)     | Дає змогу об'єктам змінювати поведінку в залежності від їхнього стану. Ззовні створюється враження, ніби змінився клас об'єкта.     |
| **Strategy** <br> Стратегія  | ![](https://refactoring.guru/images/patterns/cards/strategy-mini.png)     | Визначає сімейство схожих алгоритмів і розміщує кожен з них у власному класі. Після цього алгоритми можна заміняти один на інший прямо під час виконання програми.     |
| **Template Method** <br> Шаблонний метод  | ![](https://refactoring.guru/images/patterns/cards/template-method-mini.png)     | Визначає кістяк алгоритму, перекладаючи відповідальність за деякі його кроки на підкласи. Патерн дозволяє підкласам перевизначати кроки алгоритму, не змінюючи його загальної структури.     |
| **Visitor** <br> Відвідувач  | ![](https://refactoring.guru/images/patterns/cards/visitor-mini.png)     | Дає змогу додавати до програми нові операції, не змінюючи класи об'єктів, над якими ці операції можуть виконуватися.     |
