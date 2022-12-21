# Работа при наличии собственного `Configuration.Provider` в приложении

Библиотеки edna инициализируется автоматически. 


Но, если в приложении реализован собственный `Configuration.Provider`, для корректной работы библиотеки требуется добавить следующий код в метод onCreate приложения: 

```kotlin
   override fun onCreate() {
        super.onCreate()
        AppInitializer.getInstance(applicationContext)
            .initializeComponent(PushXInitializer::class.java) 
        //…
    }
```
