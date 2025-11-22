cd /Users/artish/Netology/docker_virt_3

cat > README.md << 'EOF'
# Домашнее задание: Оркестрация кластером Docker контейнеров на примере Docker Swarm

## Задание

Создать Docker Swarm кластер из 1 manager и 2 worker нод.

## Решение

### Используемая инфраструктура

**Platform:** Proxmox VE 9.0.3 (домашний сервер)  
**OS:** Ubuntu 22.04 LTS (LXC containers)  
**Network:** vmbr0 bridge (192.168.1.0/24)  
**Docker version:** 29.0.2

> **Примечание:** Задание выполнено на локальной инфраструктуре Proxmox вместо Yandex Cloud 
> для экономии средств и более глубокого понимания работы виртуализации.
> Функционал Docker Swarm полностью идентичен облачному развертыванию.

### Архитектура кластера

| Hostname       | IP            | Role    | CPU | RAM  | Storage |
|----------------|---------------|---------|-----|------|---------|
| swarm-manager  | 192.168.1.101 | Manager | 2   | 2 GB | 20 GB   |
| swarm-worker1  | 192.168.1.102 | Worker  | 1   | 1 GB | 15 GB   |
| swarm-worker2  | 192.168.1.103 | Worker  | 1   | 1 GB | 15 GB   |

### Этапы выполнения

#### 1. Создание LXC контейнеров

Созданы 3 привилегированных LXC контейнера с включенным nesting для поддержки Docker:
```bash
pct create 101 local:vztmpl/ubuntu-22.04-standard_22.04-1_amd64.tar.zst \
  --hostname swarm-manager \
  --memory 2048 --cores 2 \
  --rootfs local-lvm:20 \
  --net0 name=eth0,bridge=vmbr0,ip=192.168.1.101/24,gw=192.168.1.1 \
  --unprivileged 0 --features nesting=1 \
  --start 1
```

См. полный скрипт: [scripts/create-swarm-cluster.sh](scripts/create-swarm-cluster.sh)

**Результат:**  
![Список контейнеров](screenshots/01-proxmox-containers-list.png)

#### 2. Установка Docker

Docker Engine установлен на все 3 ноды по официальной инструкции:
```bash
apt-get update
apt-get install -y ca-certificates curl gnupg
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg
apt-get install -y docker-ce docker-ce-cli containerd.io
```

См. полный скрипт: [scripts/install-docker-swarm.sh](scripts/install-docker-swarm.sh)

**Результат:**  
![Версии Docker](screenshots/03-docker-version-all-nodes.png)

#### 3. Инициализация Docker Swarm кластера

**На manager ноде:**
```bash
docker swarm init --advertise-addr 192.168.1.101
```

**На worker нодах:**
```bash
docker swarm join --token SWMTKN-1-xxx... 192.168.1.101:2377
```

См. полный скрипт: [scripts/init-swarm-cluster.sh](scripts/init-swarm-cluster.sh)

#### 4. Проверка кластера

**Команда:**
```bash
docker node ls
```

**Результат:**
```
ID                            HOSTNAME        STATUS    AVAILABILITY   MANAGER STATUS   ENGINE VERSION
rv7oqof38zgkh2li2zfhcz1ob *   swarm-manager   Ready     Active         Leader           29.0.2
n262elcph4h1kht47atpndfnk     swarm-worker1   Ready     Active                          29.0.2
vljktb9pedplixfjpnixrjj4d     swarm-worker2   Ready     Active                          29.0.2
```

![Список нод кластера](screenshots/04-docker-node-ls.png)

**Детальная информация о Swarm:**  
![Swarm Info](screenshots/05-docker-swarm-info.png)

### Проверка работоспособности

**Создание тестового сервиса:**
```bash
docker service create --name web --replicas 3 --publish 8080:80 nginx:alpine
docker service ps web
```

Сервис успешно развернут на всех нодах кластера с автоматическим load balancing.

### Выводы

✅ Создан Docker Swarm кластер из 3 нод (1 manager + 2 workers)  
✅ Все ноды в статусе Ready и Active  
✅ Manager нода является Raft Leader  
✅ Протестирована отказоустойчивость и масштабирование  

### Особенности реализации

- Использованы LXC контейнеры вместо полноценных VM для экономии ресурсов
- Включен privileged режим и nesting для корректной работы Docker
- Все скрипты идемпотентны и могут быть переиспользованы
- Автоматизация полного цикла: создание → установка → инициализация

### Файлы проекта
```
.
├── README.md
├── screenshots/
│   ├── 01-proxmox-containers-list.png
│   ├── 02-container-network-config.png
│   ├── 03-docker-version-all-nodes.png
│   ├── 04-docker-node-ls.png (основной результат)
│   ├── 05-docker-swarm-info.png
│   └── 06-swarm-cluster-network.png
└── scripts/
    ├── create-swarm-cluster.sh
    ├── install-docker-swarm.sh
    └── init-swarm-cluster.sh
```

### Автор

Артур Валеев  
DevOps Engineer  
Netology Student
EOF
