# Инициализация библиотеки

Библиотека инициализируется автоматически, если параметр `edna_app_id` указан в манифестве приложения.

Для ручной инициализации передайте параметр `edna_app_id` в методе onCreate приложения:

```kotlin
    override fun onCreate() {
        super.onCreate()
        PushX.initialize(applicationContext, "edna_app_id")
    }
```