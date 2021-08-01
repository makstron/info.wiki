# Creational patterns (Породжувальні патерни)


## Абстрактна фабрика (Abstract Factory)

Породжувальний патерн проектування, що дає змогу створювати сімейства пов’язаних об’єктів, не прив’язуючись до конкретних класів створюваних об’єктів.

### Застосування
* Коли бізнес-логіка програми повинна працювати з різними видами пов’язаних один з одним продуктів, незалежно від конкретних класів продуктів.
* Коли в програмі вже використовується Фабричний метод, але чергові зміни передбачають введення нових типів продуктів.
* Вхідні до родини взаємозв'язані об'єкти повинні використовуватися разом і необхідно забезпечити виконання цього обмеження

![Structure](https://refactoring.guru/images/patterns/diagrams/abstract-factory/structure.png)
<br>
![Structure](https://upload.wikimedia.org/wikipedia/commons/f/f0/AbstractFactoryUml.png)

[Wikipedia](https://uk.wikipedia.org/wiki/%D0%90%D0%B1%D1%81%D1%82%D1%80%D0%B0%D0%BA%D1%82%D0%BD%D0%B0_%D1%84%D0%B0%D0%B1%D1%80%D0%B8%D0%BA%D0%B0)
<br>
[Refactoring.guru](https://refactoring.guru/uk/design-patterns/abstract-factory)


## Фабричний метод (Factory Method)

Породжувальний патерн проектування, який визначає загальний інтерфейс для створення об’єктів у суперкласі, дозволяючи підкласам змінювати тип створюваних об’єктів.

### Застосування
* Класу не відомо заздалегідь, об'єкти яких саме класів йому потрібно створювати
* Коли ви хочете надати користувачам можливість розширювати частини вашого фреймворку чи бібліотеки

![Structure](https://refactoring.guru/images/patterns/diagrams/factory-method/structure.png)
<br>
![Structure](https://upload.wikimedia.org/wikipedia/commons/1/1a/Factory_Method_design_pattern.png)

[Wikipedia](https://uk.wikipedia.org/wiki/%D0%A4%D0%B0%D0%B1%D1%80%D0%B8%D1%87%D0%BD%D0%B8%D0%B9_%D0%BC%D0%B5%D1%82%D0%BE%D0%B4_(%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD_%D0%BF%D1%80%D0%BE%D1%94%D0%BA%D1%82%D1%83%D0%B2%D0%B0%D0%BD%D0%BD%D1%8F))
<br>
[Refactoring.guru](https://refactoring.guru/uk/design-patterns/factory-method)


## Одинак (Singleton)

Гарантує, що клас матиме тільки один екземпляр, і забезпечує глобальну точку доступу до цього екземпляра

### Застосування
* Коли в програмі повинен бути єдиний екземпляр якого-небудь класу, доступний усім клієнтам (наприклад, спільний доступ до бази даних з різних частин програми)
* єдиний екземпляр повинен розширюватись шляхом успадкування, та клієнтам потрібно мати можливість працювати з розширеним екземпляром не змінюючи свій код

![Structure](https://refactoring.guru/images/patterns/diagrams/singleton/structure-uk.png)
<br>
![Structure](https://upload.wikimedia.org/wikipedia/commons/d/d9/Singleton_design_pattern.png)

[Wikipedia](https://uk.wikipedia.org/wiki/%D0%9E%D0%B4%D0%B8%D0%BD%D0%B0%D0%BA_(%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD_%D0%BF%D1%80%D0%BE%D1%94%D0%BA%D1%82%D1%83%D0%B2%D0%B0%D0%BD%D0%BD%D1%8F))
<br>
[Refactoring.guru](https://refactoring.guru/uk/design-patterns/singleton)


## Будівник (Builder)

Породжувальний патерн проектування, що дає змогу створювати складні об’єкти крок за кроком. Будівельник дає можливість використовувати один і той самий код будівництва для отримання різних відображень об’єктів. <br>
На відміну від шаблону абстрактної фабрики і фабричного методу, ціль яких є застосування поліморфізму, задачею шаблону будівельника є забезпечення реалізації анти-шаблону телескопічного (багатоступеневого) конструювання. Анти-шаблон «телескопічний конструктор» коли різна комбінація параметрів конструктора призводить до появи експоненційної множини конструкторів. Замість того, щоб використовувати набір конструкторів, використовують шаблон будівельник, згідно якого використовують інший об'єкт (будівельник), що отримує на вхід вхідні параметри по одному, крок за кроком, і повертає за один прохід результуючий створений об'єкт.

### Застосування
* алгоритм створення складного об'єкта не повинен залежати від того, з яких частин складається об'єкт та як вони стикуються поміж собою
* процес конструювання повинен забезпечити різні подання об'єкта, що конструюється

![Structure](https://refactoring.guru/images/patterns/diagrams/builder/structure.png)
<br>
![Structure](https://upload.wikimedia.org/wikipedia/commons/6/69/%22%D0%91%D1%83%D0%B4%D1%96%D0%B2%D0%B5%D0%BB%D1%8C%D0%BD%D0%B8%D0%BA%22.png)

[Wikipedia](https://uk.wikipedia.org/wiki/%D0%91%D1%83%D0%B4%D1%96%D0%B2%D0%BD%D0%B8%D0%BA_(%D1%88%D0%B0%D0%B1%D0%BB%D0%BE%D0%BD_%D0%BF%D1%80%D0%BE%D1%94%D0%BA%D1%82%D1%83%D0%B2%D0%B0%D0%BD%D0%BD%D1%8F))
<br>
[Refactoring.guru](https://refactoring.guru/uk/design-patterns/builder)


## Прототип (Prototype)





## Впровадження залежностей (Dependency Injection)
## Отримання ресурсу є ініціалізація (Resource Acquisition Is Initialization)
## Відкладена ініціалізація (Lazy initialization)
## Пул об'єктів (Object pool)
## Мультитон (Multiton pattern)