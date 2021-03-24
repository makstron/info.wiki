Dagger is a fully static, compile-time dependency injection framework for Java, Kotlin, and Android.

## Setup

```gradle
apply plugin: 'kotlin-kapt'
```
```gradle
dependencies {
    kapt "com.google.dagger:dagger-compiler:$dagger_version"
    implementation "com.google.dagger:dagger:$dagger_version"
}
```
Android extension
```gradle
dependencies {
    kapt "com.google.dagger:dagger-android-processor:$dagger_version"
    implementation "com.google.dagger:dagger-android:$dagger_version"
}
```
```gradle
ext {
    dagger_version = '2.28.3'
}
```


## @Inject

Существует несколько способов запроса зависимости
1) Внедрение в конструктор класса
2) Если один из конструкторов класса помечен этой аннотацией, то компонент использует этот конструктор, чтобы создать объект без участия модулей.
```java
//тут можно поместить @Scope зависимости
public class ManagerA{
  @Inject
  public ManagerA(Context context){ /* */}
}
```
3) Внедрение через метод. Метод будет выполнен после вызова конструктора
```java
@Inject
public void register(SomeDepends depends){
  depends.register(this);
}
```
4) Внедрение в поля класса. Поля должны быть не приватными и не финальными
```java
@Inject ManagerB managerB;
```
5) Вызов геттера необходимого нам объекта. Этот геттер также используется для связывания нескольких графов зависимостей.
```java
managerA = component.getManagerA();
```

## @Module

Модуль – это фабрика объектов, разрешающая наши зависимости (это классы, способные создавать экземпляры определенных классов).

Модуль должен быть помечен аннотацией `@Module`, а методы, генерирующие зависимости, – `@Provides`. И если необходимо отметить область видимости, то модуль помечаем одной из аннотаций `@Scope`.<br />
Имена методов значения не имеют: Dagger смотрит лишь на сигнатуры.<br />
Аннотация `@Module` может содержать в себе другие модули. Таким образом зависимости, содержащиеся в них, будут доступны в ссылающемся на них модуле.

```java
@Module(includes={SomeModule1.class, SomeModule2.class})
public class YahooWeatherModule {
    @Provides
    WeatherService provideWeatherService() {
        return new YahooWeather();
    }
}
```

Модуль может содержать конструктор с параметром, если для разрешения зависимостей ему нужны данные извне.

```java
@Module
class AppModule{
  Application app;
  AppModule(App app){
    this.app = app;
  }
  @PerApplication
  @Provides
  Context provideContext(){return app;}
}
```

## @Component

Компонент является связующим звеном между модулями и просителями зависимостей. 

Отдать зависимость можно 
* через метод компонента (в который будет передан объект, запрашивающий зависимости) 
* через геттер (который вернёт зависимость). 
<br />В одном компоненте могут быть как методы, так и геттеры. Названия методов или геттеров не важны.

В обоих случаях мы сначала создаём интерфейс и помечаем его аннотацией `@Component` или `@Subcomponent`. Далее указываем, как будут разрешаться зависимости. Необходимо добавить список модулей, которые будут генерировать зависимости.

```java
@Component(modules={AppModule.class})
interface AppComponent{
  void injectInto(App holder);
  ManagerA getManagerA ();
}
```


## SubComponent

Сабкомпоненты - это просто компоненты, которые наследуют и расширяют родительский компонент. Т.е. кроме объектов в своих модулях, они видят и все объекты из модулей родительского компонента. 

```java
@Subcomponent(modules={MailModule.class})
public interface MailComponent {
 
}
```

Метод создания сабкомпонента описывается в родительском компоненте

```java
@Component(modules = {AppModule.class})
public interface AppComponent {
 
    MailComponent createMailComponent();
 
}
```
А реализация метода остается за даггером.






https://medium.com/android-news/7-steps-to-implement-dagger-2-in-android-dabc16715a3a

