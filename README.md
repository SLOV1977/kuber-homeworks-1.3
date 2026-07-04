# Домашнее задание к занятию `«Запуск приложений в K8S»` - `Рахманов Александр`

### Цель задания

В тестовой среде для работы с Kubernetes, установленной в предыдущем ДЗ, необходимо развернуть Deployment с приложением, состоящим из нескольких контейнеров, и масштабировать его.

------

### Чеклист готовности к домашнему заданию

1. Установленное k8s-решение (например, MicroK8S).
2. Установленный локальный kubectl.
3. Редактор YAML-файлов с подключённым git-репозиторием.

------

### Инструменты и дополнительные материалы, которые пригодятся для выполнения задания

1. [Описание](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) Deployment и примеры манифестов.
2. [Описание](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/) Init-контейнеров.
3. [Описание](https://github.com/wbitt/Network-MultiTool) Multitool.

------

### Задание 1. Создать Deployment и обеспечить доступ к репликам приложения из другого Pod

1. Создать Deployment приложения, состоящего из двух контейнеров — nginx и multitool. Решить возникшую ошибку.

[**deployment-web-multitool.yaml**](https://github.com/SLOV1977/kuber-homeworks-1.3/tree/main/task1/deployment-web-multitool.yaml)


![Создание Deployment приложения на API-сервере `Kubernetes`](https://github.com/SLOV1977/kuber-homeworks-1.3/tree/main/img/001.png)

![Создание Deployment приложения на API-сервере `Kubernetes`](img/001.png)

2. После запуска увеличить количество реплик работающего приложения до 2.

![Переконфигурирование запущенного приложения после увеличения количества реплик](https://github.com/SLOV1977/kuber-homeworks-1.3/tree/main/img/002.png)

![Переконфигурирование запущенного приложения после увеличения количества реплик](img/002.png)

3. Продемонстрировать количество подов до и после масштабирования.

Смотри иллюстрации выше.  

4. Создать Service, который обеспечит доступ до реплик приложений из п.1.

[**service-web-multitool.yaml**](https://github.com/SLOV1977/kuber-homeworks-1.3/tree/main/task1/service-web-multitool.yaml)


![Создание Service `web-multitool-service` на API-сервере `Kubernetes`](https://github.com/SLOV1977/kuber-homeworks-1.3/tree/main/img/003.png)

![Создание Service `web-multitool-service` на API-сервере `Kubernetes`](img/003.png)

5. Создать отдельный Pod с приложением multitool и убедиться с помощью `curl`, что из пода есть доступ до приложений из п.1.

[**multitool-test-pod.yaml**](https://github.com/SLOV1977/kuber-homeworks-1.3/tree/main/task1/service-web-multitool.yaml)


![Создание Pod `netology-web` на API-сервере `Kubernetes`](https://github.com/SLOV1977/kuber-homeworks-1.3/tree/main/img/004.png)

![Создание Pod `netology-web` на API-сервере `Kubernetes`](img/004.png)


![Проверка с помощью `curl` доступности `nginx` и `multitool`](https://github.com/SLOV1977/kuber-homeworks-1.3/tree/main/img/005.png)

![Проверка с помощью `curl` доступности `nginx` и `multitool`](img/005.png)

------

### Задание 2. Создать Deployment и обеспечить старт основного контейнера при выполнении условий

1. Создать Deployment приложения nginx и обеспечить старт контейнера только после того, как будет запущен сервис этого приложения.

[**deployment-nginx-init.yaml**](https://github.com/SLOV1977/kuber-homeworks-1.3/tree/main/task2/deployment-nginx-init.yaml)

2. Убедиться, что nginx не стартует. В качестве Init-контейнера взять busybox.
3. Создать и запустить Service. Убедиться, что Init запустился.

[**service-nginx-init.yaml**](https://github.com/SLOV1977/kuber-homeworks-1.3/tree/main/task2/service-nginx-init.yaml)

4. Продемонстрировать состояние пода до и после запуска сервиса.

![Задание 2. Пункты 1 - 4](https://github.com/SLOV1977/kuber-homeworks-1.3/tree/main/img/006.png)

![Задание 2. Пункты 1 - 4](img/006.png)

------

### Правила приема работы

1. Домашняя работа оформляется в своем Git-репозитории в файле README.md. Выполненное домашнее задание пришлите ссылкой на .md-файл в вашем репозитории.
2. Файл README.md должен содержать скриншоты вывода необходимых команд `kubectl` и скриншоты результатов.
3. Репозиторий должен содержать файлы манифестов и ссылки на них в файле README.md.

------
