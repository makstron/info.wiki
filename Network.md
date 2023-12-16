## HATEOAS 

HATEOAS - (Hypermedia as the Engine of Application State) 

Можливі дії залежать від стану ресурсу.
З HATEOAS клієнт взаємодіє з мережевим застосунком, сервери якого динамічно надають інформацію через [гіпермедіа](https://uk.wikipedia.org/wiki/%D0%93%D1%96%D0%BF%D0%B5%D1%80%D0%BC%D0%B5%D0%B4%D1%96%D0%B0). Клієнт [REST](https://uk.wikipedia.org/wiki/REST) не потребує попередніх знань про те, як взаємодіяти з застосунком або сервером поза загальним розумінням [гіпермедіа](https://uk.wikipedia.org/wiki/%D0%93%D1%96%D0%BF%D0%B5%D1%80%D0%BC%D0%B5%D0%B4%D1%96%D0%B0).

### Приклад

Request

```
GET /accounts/12345/ HTTP/1.1
Host: bank.example.com
Accept: application/vnd.acme.account+json
...
```

Response

```
HTTP/1.1 200 OK
Content-Type: application/vnd.acme.account+json
Content-Length: ...

{
    "account": {
        "account_number": 12345,
        "balance": {
            "currency": "usd",
            "value": 100.00
        },
        "links": {
            "deposit": "/accounts/12345/deposit",
            "withdraw": "/accounts/12345/withdraw",
            "transfer": "/accounts/12345/transfer",
            "close": "/accounts/12345/close"
        }
    }
}
```

# TCP
# HTTP
# REST gRPC GraphQL



\
\
\
\
https://uk.wikipedia.org/wiki/HATEOAS