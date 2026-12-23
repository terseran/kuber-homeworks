# Домашняя работа к занятию «Запуск приложений в K8S»

### Задание 1. Создать Deployment и обеспечить доступ к репликам приложения из другого Pod
Создал [файл deployment.yml](./app/deployment.yml)

Вывод с одной репликой:

![alt text](image.png)

Массштабировал до 2-ух реплик:

![alt text](image-1.png)

Создал [файл service.yml](./app/service.yml)

Создал [файл multitool-check.yml](./app/multitool-check.yml)

Проверил curl из пода в приложение из deployment:

![alt text](image-2.png)


### Задание 2. Создать Deployment и обеспечить старт основного контейнера при выполнении условий

Создал [файл nginx-deployment.yml](./app/nginx-deployment.yml)

Проверил запуск контейнера nginx без сервиса:

![alt text](image-3.png)

Создал [файл nginx-svc.yml](./app/nginx-svc.yml)

Проверил ещё раз:

![alt text](image-4.png)

Всё ОК!