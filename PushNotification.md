# PushNotification

Структура сообщения PushNotification.

Предоставляется приложению в качестве входящего параметра в методе [[PushXEventHandler.onNewPushMessage|PushXEventHandler]] 

<table>
<tr><td>
<b>Имя</b>
</td><td>
<b>Тип</b>
</td><td>
<b>Описание</b>
</td></tr>
<tr><td>

`id`
</td><td>

`Int`
</td><td>
Идентификатор сообщения для передачи в уведомление. Используется при отображении и скрытии уведомления библиотекой
</td></tr>
<tr><td>

`messageId`
</td><td>

`String`
</td><td>
Идентификатор уведомления в системе edna
</td></tr>
<tr><td>

`title`
</td><td>

`String`
</td><td>
Заголовок для уведомления
</td></tr>
<tr><td>

`message`
</td><td>

`String`
</td><td>
Текст для уведомления
</td></tr>
<tr><td>

`logoURL`
</td><td>

`String`
</td><td>
Ссылка на изображение для уведомления
</td></tr>
<tr><td>

`deeplink`
</td><td>

`String`
</td><td>
Ссылка пуша, переданная в качестве действия при переходе пользователя по уведомлению
</td></tr>
<tr><td>

`bigTitle`
</td><td>

`String`
</td><td>
Заголовок для расширенного уведомления
</td></tr>
<tr><td>

`bigMessage`
</td><td>

`String`
</td><td>
Текст для расширенного уведомления
</td></tr>
<tr><td>

`bigPictureUrl`
</td><td>

`String`
</td><td>
Ссылка на изображение для расширенного уведомления
</td></tr>
<tr><td>

`actions`
</td><td>

`List<ButtonAction>`
</td><td>

Список переданных для уведомления кнопок. Класс `ButtonAction` содержит переданные наименование кнопки, строку для перехода при нажатии кнопки пользователем, а также идентификатор сообщения
</td></tr>
<tr><td>

`customParams`
</td><td>

`Map<String, String>`
</td><td>
Набор других дополнительных параметров переданных вместе с уведомлением
</td></tr>
<tr><td>

`channelName`
</td><td>

`String`
</td><td>
Наименование канала уведомлений
</td></tr>
<tr><td>

`vibration`
</td><td>

`List<Long>`
</td><td>
Паттерн вибрации для уведомления (канала уведомлений)
</td></tr>
<tr><td>

`lights`
</td><td>

`Int`
</td><td>
Цвет для светового идентификатора 
</td></tr>
<tr><td>

`soundFileName`
</td><td>

`String`
</td><td>
Наименование звукового файла из ресурсов приложения, переданное для уведомления 
</td></tr>
<tr><td>

`chlSentAt`
</td><td>

`String`
</td><td>
Время отправки сообщения с сервера 
</td></tr>
<tr><td>

`channelId`
</td><td>

`String`
</td><td>
Идентификатор канала уведомлений
</td></tr>
<tr><td>

`channelPriority`
</td><td>

`Int`
</td><td>
Приоритет для канала уведомлений
</td></tr>
<tr><td>

`thumbnailIconUrl`
</td><td>

`String`
</td><td>
Ссылка на изображение для отображения в статус-баре устройства для уведомления. По умолчанию используется основная иконка приложения
</td></tr>
<tr><td>

`thumbnailIconColor`
</td><td>

`Int`
</td><td>
Цвет для иконки, кнопок и вспомогательного текста уведомления. По умолчанию не устанавливается – используется цвет по умолчанию, из цветовой палитры текущей темы устройства
</td></tr>
</table>

