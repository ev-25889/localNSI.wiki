localNSI wiki
### Обновление таблиц "discipline" (RootRegistryElement), "eduprogram" (EducationLevelHighschool): 
Таблица "discipline" (RootRegistryElement):


1. Поля, приходящие из Тандема обновляются кодом, библиотекой - sqlalchemy при получении Soap запроса от Тандема
2. Поля информации - (статус, дата) - обновляются при любом обновлении таблицы триггерными функциями в СУБД 
3. Поля ответа - (gisscos_id, responce) - обновляются при получении ответа от гис при отправке rest запроса.   

