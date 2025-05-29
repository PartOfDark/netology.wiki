# Задание 1

![image](https://github.com/user-attachments/assets/017411e8-5a23-436c-a934-e52a13357eb9)

own secret vars store.
personal.auto.tfvars

![image](https://github.com/user-attachments/assets/52880716-bec1-41e0-9aee-c99596cf176d)
![image](https://github.com/user-attachments/assets/1b6eee65-c97d-47ad-9101-9081a87bd5c2)
![image](https://github.com/user-attachments/assets/5ed0967c-766b-4e3e-bbdb-58851f0a9e59)
![image](https://github.com/user-attachments/assets/0b6ed3e9-a2c6-41ab-9129-3f4f514a4464)
![image](https://github.com/user-attachments/assets/d408f6ab-322b-4451-b27f-37d0722b8e13)
автоматически апрувает изменения(удалил старый контейнер, создал новый), может пригодиться в пайплайне ci cd, но не уверен, что это безопасно. Можно ли это будет откатить, пока не знаю.
![image](https://github.com/user-attachments/assets/f0f5348c-44a0-4f70-9a4e-14b282967e68)


***
# Задание 2
Это было интересно конечно, но чет пришлось попотеть)
Что последовательность для запуска:
1)terraform apply -target=yandex_compute_instance.vm
*Поднимаем вм, устанавливаем докер, подключаемся по ssh*
2)terraform apply
*качаем имедж, поднимаем контейнер с mysql*
3)Заходим в контейнер, проверяем env 
![image](https://github.com/user-attachments/assets/ea448e2f-d34b-4689-a2b8-7336c10e3d0f)



