# Задача 1
***
https://hub.docker.com/repository/docker/ricksick/custom-nginx/general

# Задача 2
***
![image](https://github.com/user-attachments/assets/fefb3362-b6bf-4354-b4ff-9b93fee82450)
![image](https://github.com/user-attachments/assets/bf95caa8-6637-4c12-bca6-e1de0df2b14c)
![image](https://github.com/user-attachments/assets/2860e782-df4d-408e-b324-fc01ff6105f3)

# Задача 3
***
![image](https://github.com/user-attachments/assets/051eb202-97cb-4ca4-ad4b-db5e17dc071e)
![image](https://github.com/user-attachments/assets/17463f67-98e0-4a20-bc16-554c8e209899)
контейнер остановился т.к. мы прервали его основной процесс с PID 1
![image](https://github.com/user-attachments/assets/b3788b8d-4787-4942-b640-e689a0f92a80)
![image](https://github.com/user-attachments/assets/6a760e43-c432-4ef1-9440-5793286c75fe)
![image](https://github.com/user-attachments/assets/5ccfbaa3-6aa5-47f8-b652-7393512d92d5)
Порт хоста еще на 80 направлен, в контейнере nginx слушает 81. Соответственно, видим ошибку.
![image](https://github.com/user-attachments/assets/a4e7e3d4-453f-4c6d-89b9-9dd2a499300b)

# Задача 4
***
![image](https://github.com/user-attachments/assets/4375bf4e-d155-49e4-b512-66563c83d120)
![image](https://github.com/user-attachments/assets/9930ac3b-6c01-4548-aa23-b67f5c9892c1)
![image](https://github.com/user-attachments/assets/99df54e0-5a3b-4681-a9e7-05f96880bfe8)

# Задача 5
***
![image](https://github.com/user-attachments/assets/253c6f23-aa6c-46cc-8664-7b5209e01183)
Compose prefers the canonical compose.yaml.
![image](https://github.com/user-attachments/assets/3b96ad1a-39fe-4deb-8bee-647b7bed1e67)
![image](https://github.com/user-attachments/assets/45bf8e06-dd66-4772-a8ef-4bcf4a175276)
![image](https://github.com/user-attachments/assets/561d822d-c0d3-436f-9175-69bf88377624)
![image](https://github.com/user-attachments/assets/cb41c6c6-ee48-4c5a-8116-37a3dc1550cd)

говорится, что найдены осиротевшие контейнеры, если запустить с флагом --remove-orphans, то удалятся соответствующие контейнеры.
![image](https://github.com/user-attachments/assets/b7dbfbdf-eca3-496f-a2c8-6160f2c5a9c9)

Как видим, контейнеры и сеть были удалены.
