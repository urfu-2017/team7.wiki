В этой статье описана схема хранилища в HruDB.
# Общие положения
- Хранилище представляет собой несколько коллекций однотипных документов.
- В качестве имен коллекций используются существительные в единственном числе.
- Имена коллекций и полей в документах записаны в lowerCamelCase
- Поле с идентификатором назвается в формате "[TableName]Id", имеет тип string и хранит в себе GUID

# Схемы документов
## Chat
Ключ hruDB : Chat_[chatId]
 - chatId : String
 - name : String
 - userIds : String[] **Здесь данные дублируют User.chatIds**

## User
Ключ hruDB : Users

_все пользователи хранятся под одним ключом и фильтруются на сервере._
 - userId : String
 - username : String
 - avatarUrl : String
 - chatIds : String[] **Здесь данные дублируют Chat.userIds**

## Message
Ключ hruDB : Message_[chatId]
 - messageId : String
 - chatId : String
 - timestamp : Date
 - authorUserId : String
 - content : Object
 - originalString : String