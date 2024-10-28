1. Пока отключил авторизации, для более простого тестирования запросов.

2. При запросе GetById в OrderController в методе GetOrderListByIdAsync сервиса OrderService на 26 строке выдаёт странную ошибку, что из _dbContext оно будто вообще не извлекает никаких данных, хотя в дебаге оно внутри  там всё есть. 

![изображение](https://github.com/user-attachments/assets/b7bd6e2b-efd9-4465-9aa0-54ca40f1a0b1)
![изображение](https://github.com/user-attachments/assets/cca7f1cc-744e-4f0a-a891-3d22b81f7eab)
![изображение](https://github.com/user-attachments/assets/22d47644-bf21-4a1f-946e-684fcae57cb0)
