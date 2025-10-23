# Переход по уведомлению в стороннее приложение

Начиная с версии 2.6.0 добавлена возможность перехода по уведомлению в стороннее приложение.
Список общих интентов указан на странице https://developer.android.com/guide/components/intents-common. 
Поддерживаемая структура уведомления с интентом во внешнее приложение представлена в таблице.

| Имя            | Описание                                                                                             | Пример                                                                                                              |
|----------------|------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| deepLinkType   | Тип намерения _android.intent.action.*_                                                                | "android.intent.action.VIEW" <br>"android.intent.action.SENDTO"                                                     |
| deeplink       | Данные, которые буду переданы для соответствующего типа _deepLinkType_                                 | "tel:2125551212" <br>"geo:0,0?q=1600+Amphitheatre+Parkway%2C+CA"                                                    |
| catchDeepLink  | Внутренний параметр, отвечающий за захват события основным приложением и вызов коллбэка _onHideByAction_ | "true" — действие передается; <br>"false" — действие не передается                                                  |
| deepLinkExtra  | Дополнительные параметры интента, где _deepLinkExtra_ является частью ключа                            | deepLinkExtra_subject — параметр темы для создания MMS; <br>deepLinkExtra_sms_body — параметр текстового сообщения  |

Ниже приведен пример структуры для перехода в приложение карт https://developer.android.com/guide/components/intents-common?hl=ru#Maps.

```json
    {
      "deepLinkType": "android.intent.action.VIEW",
      "deeplink": "geo:0,0?q=1600+Amphitheatre+Parkway%2C+CA",
      "catchDeepLink": "true"
    }
```
Пример структуры для открытия сайта или приложения через соответствие домена https://developer.android.com/guide/components/intents-common?hl=ru#Browser.

```json
    {
      "deepLinkType": "android.intent.action.VIEW",
      "deeplink": "https://edna.ru/",
      "catchDeepLink": "true"
    }
```

Пример структуры для создания сообщения и использования экстра-данных.

```json
    {
      "deepLinkType": "android.intent.action.SENDTO",
      "deeplink": "sms:123456",
      "catchDeepLink": "true",
      "deepLinkExtra_subject": "test",
      "deepLinkExtra_sms_body": "test_text"
    }
```