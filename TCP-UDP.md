# TCP
Transmission control protocol

# UDP
UDP – це абревіатура від User Datagram Protocol, що перекладається як Протокол датаграм користувача. Це протокол транспортного рівня мережі Інтернет, який використовується для передачі даних без підтвердження доставки. UDP є необов’язковим протоколом, який використовується для передачі даних, які не потребують надійного зв’язку, таких як потокове відео та аудіо, ігри в режимі реального часу та мережеві додатки, такі як DNS.

UDP не гарантує, що дані будуть доставлені в порядку або що вони не будуть загублені або пошкоджені в дорозі. Однак він забезпечує швидку та ефективну передачу даних.

UDP працює за допомогою передачі пакетів даних, які називаються датаграмами. Датаграма містить адресу відправника, адресу отримувача та дані, які потрібно передати. UDP не додає жодної додаткової інформації до датаграми, такої як контроль помилок або контроль потоку.

UDP-протокол має такі переваги:
* Швидкість: UDP є дуже швидким протоколом, оскільки він не додає жодної додаткової інформації до датаграми.
* Ефективність: UDP є дуже ефективним протоколом, оскільки він не витрачає час на перевірку помилок або контроль потоку.
* Простота: UDP є простим протоколом, що полегшує його реалізацію.

UDP також має такі недоліки:
* Ненадійний: UDP не гарантує, що дані будуть доставлені в порядку або що вони не будуть загублені або пошкоджені в дорозі.
* Небезпека: UDP не захищає від атак, таких як перехоплення або зміна даних.


# TCP vs UDP

Differences between the protocols. The main difference between TCP (transmission control protocol) and UDP (user datagram protocol) is that TCP is a connection-based protocol and UDP is connectionless. While TCP is more reliable, it transfers data more slowly. UDP is less reliable but works more quickly.

![](https://github.com/makstron/info/blob/main/MATERIALS/Network/tcp-udp-comparison-diagram.jpg)

![](https://github.com/makstron/info/blob/main/MATERIALS/Network/TCP-vs-UDP-server-communications.png)

![](https://github.com/makstron/info/blob/main/MATERIALS/Network/udp_tcp_connection_establishment.jpg)