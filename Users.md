# Users
### user_id int unique
### username text unique
### email text unique
### age int
### weight double
### height double
### password text
### is_auth bool (не участвует при регистрации пользователя)

Регистрация будет состоять из двух этапов
1. Параметры самого пользователя, такие как: age, weight, height
2. Идентификация профиля: username, email, password

