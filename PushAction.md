# PushAction 

Класс `PushAction` является вспомогательным для упрощения обработки взаимодействия пользователя с уведомлениями отрисованными силами библиотеки. Класс является изолированным и имеет двух наследников – `DeeplinkAction` и `ButtonAction`. 

Пример кода обработки перехода пользователя по уведомлению в методе  `onNewIntent` или `onCreate` стартового Activity приложения: 

```kotlin
    override fun onNewIntent(intent: Intent?) {
        super.onNewIntent(intent)
    
        intent?.extras?.getParcelable<PushAction>(PUSH_ACTION_KEY)?.let {
            // TODO: Дальнейшая навигация пользователя с учётом переданного action
        }
    
    }
```
В классе PushAction можно получить доступ к дополнительному параметру сообщения — настраиваемой паре `ключ:значение`.
В примере ключом является «someKey»:

```kotlin
    intent?.extras?.getParcelable<PushAction>("action")?.let {
        val extraParams = intent.extras?.getBundle("action_params")
		   var value = extraParams.getString("someKey")
}

```


Общие методы класса:

<table>
<tr><td>
<b>Имя</b>
</td><td>
<b>Описание</b>
</td></tr>
<tr><td>

`String getAction()`
</td><td>

Метод возвращает строку переданную в параметре [[deeplink|PushNotification]] при переходе пользователя по уведомлению, или [[action|PushNotification]] переданный для кнопки при переходе пользователя по кнопке.
</td></tr>
<tr><td>

`String getTitle()`
</td><td>

Метод возвращает наименование кнопки, по которой был произведён переход. Для [[deeplink|PushNotification]] возвращается null.
</td></tr>
<tr><td>

`String getMessageId ()`
</td><td>

Метод возвращает идентификатор [[PushNotification.messageId|PushNotification]] сообщения, с уведомлением по которому провзаимодействовал пользователь.
</td></tr>
</table>
