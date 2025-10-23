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

и удалить инициализатор библиотеки com.edna.android.push_x.PushXInitializer из androidx.startup.InitializationProvider в манифесте приложения:

```xml
    <provider
        android:name="androidx.startup.InitializationProvider"
        android:authorities="${applicationId}.androidx-startup"
        tools:node="merge">
    <!-- other initializers -->
        <meta-data
            android:name="com.edna.android.push_x.PushXInitializer"
            android:value="androidx.startup"
            tools:node="remove" /> <!-- only if using manual initialization -->
    </provider>
```