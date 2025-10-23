# PushXEventHandler

Для того чтобы воспользоваться дополнительными возможностями библиотеки, в приложении нужно определить класс-наследник `com.edna.android.push_x.notification.event.PushXEventHandler` и переопределить необходимые методы родительского класса. 
Класс-наследник (в примере - `CustomEventHandler`) необходимо указать при инициализации библиотеки в методе `onCreate` приложения следующим образом:
  ```kotlin
    override fun onCreate() {
        super.onCreate()
        //..
        // CustomEventHandler – класс-наследник класса PushXEventHandler
        PushX.addEventHandler(CustomEventHandler(applicationContext))
    }
  ```

Методы класса

<table>
<tr><td>
<b>.onNewPushMessage</b>
</td></tr>
<tr><td>

  ```kotlin
    fun onNewPushMessage(
        message: PushNotification
    )
  ```
</td></tr>
<tr><td>

Метод вызывается при получении уведомления устройством. Предназначен для переопределения отображения или дополнительной обработки данных уведомления
</td></tr>
<tr><td>

Параметры:
- `message ` – структура [[PushNotification]] содержащая все параметры полученного уведомления
</td></tr>
</table>
<table>
<tr><td>
<b>.onDeviceAddressChanged</b>
</td></tr>
<tr><td>

```kotlin
    fun onDeviceAddressChanged(
        newDeviceAddress: String,
        deviceUid: String
    )
```
</td></tr>
<tr><td>

Метод вызывается после изменения значения `deviceAddress` мобильного устройства. Предназначен для передачи приложению данных необходимых для ручной регистрации
</td></tr>
<tr><td>

Параметры:
- `newDeviceAddress` – Уникальный идентификатор мобильного приложения в сервисе edna, установленного на данном устройстве
- `deviceUid` – Уникальный идентификатор устройства
</td></tr>
</table>
<table>
<tr><td>
<b>.onHidePushMessageByAction</b>
</td></tr>
<tr><td>

```kotlin
    fun onHidePushMessageByAction(
        messageId: String
    )
```
</td></tr>
<tr><td>

Метод вызывается после взаимодействия пользователя с уведомлением, для скрытия ранее отображенного уведомления. Предназначен для случаев, когда при переопределении отрисовки уведомления используется id отличный от [[PushNotification.id|PushNotification]].
</td></tr>
<tr><td>

Параметры:
- `messageId` – идентификатор уведомления для скрытия. Соответствует идентификатору [[PushNotification.messageId|PushNotification]] передаваемому в метод `onNewPushMessage`
</td></tr>
</table>