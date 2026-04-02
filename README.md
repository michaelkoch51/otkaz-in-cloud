# Домашнее задание к занятию «Отказоустойчивость в облаке» — Кочнев Михаил  
Задание 1. Конфигурация отказоустойчивого кластера в Yandex Cloud  
Цель: Создание через Terraform двух идентичных ВМ с Nginx, объединение их в таргет-группу и настройка сетевого балансировщика нагрузки (L3).  
1. Terraform Playbook  
Для реализации задачи использовались два файла: providers.tf (настройка провайдера) и main.tf (описание ресурсов).  
Файл main.tf:  
```hcl
# Динамическое получение ID актуального образа Ubuntu 22.04
data "yandex_compute_image" "ubuntu" {
  family = "ubuntu-2204-lts"
}

# Описание сети и подсети
resource "yandex_vpc_network" "network-1" {
  name = "network1"
}

resource "yandex_vpc_subnet" "subnet-1" {
  name           = "subnet1"
  zone           = "ru-central1-a"
  network_id     = yandex_vpc_network.network-1.id
  v4_cidr_blocks = ["192.168.10.0/24"]
}
```
[файл main.tf к 1 заданию](https://github.com/michaelkoch51/configs/blob/main/main.tf)  
# Создание 2-х идентичных ВМ через аргумент count  
```resource "yandex_compute_instance" "vm" {
  count = 2
  name  = "vm-${count.index}"

  resources {
    cores  = 2
    memory = 2
  }

  boot_disk {
    initialize_params {
      image_id = data.yandex_compute_image.ubuntu.id
    }
  }

  network_interface {
    subnet_id = yandex_vpc_subnet.subnet-1.id
    nat       = true # Внешний IP для установки Nginx
  }

  metadata = {
    # Автоматическая установка и запуск Nginx через Cloud-init
    user-data = <<-EOF
      #cloud-config
      package_update: true
      packages:
        - nginx
      runcmd:
        - systemctl start nginx
        - systemctl enable nginx
    EOF
    ssh-keys = "ubuntu:${file("~/.ssh/id_rsa.pub")}"
  }
}
```
# Создание целевой группы и добавление в неё созданных ВМ  
```resource "yandex_lb_target_group" "tg-1" {
  name      = "my-target-group"
  region_id = "ru-central1"

  dynamic "target" {
    for_each = yandex_compute_instance.vm
    content {
      subnet_id = yandex_vpc_subnet.subnet-1.id
      address   = target.value.network_interface.0.ip_address
    }
  }
}
```
# Создание сетевого балансировщика нагрузки
```resource "yandex_lb_network_load_balancer" "lb-1" {
  name = "my-network-load-balancer"

  listener {
    name = "my-listener"
    port = 80
    external_address_spec {
      ip_version = "ipv4"
    }
  }

  attached_target_group {
    target_group_id = yandex_lb_target_group.tg-1.id

    healthcheck {
      name = "http"
      http_options {
        port = 80
        path = "/"
      }
    }
  }
}
```

2. Скриншот статуса балансировщика и целевой группы  
На скриншоте ниже видно, что балансировщик находится в статусе Active, а обе виртуальные машины в целевой группе прошли проверку и находятся в состоянии Healthy.  
![Балансировщик](https://github.com/user-attachments/assets/ce8952db-e1ad-4e49-ae07-92334257f71e)    
![Целевая группа](https://github.com/user-attachments/assets/10b7313e-3913-48da-a2a1-95e54d43a528)    
4. Скриншот страницы Nginx по IP балансировщика  
При запросе на внешний IP-адрес балансировщика (порт 80) открывается дефолтная страница приветствия Nginx.
Результат выполнения: Инфраструктура успешно развернута на macOS с использованием Terraform и зеркала провайдера Yandex Cloud. Кластер сконфигурирован как отказоустойчивый: при выходе из строя одной ВМ балансировщик продолжит направлять трафик на вторую исправную машину.
![Nginx](https://github.com/user-attachments/assets/3de33052-abdf-45a9-9846-58844dcf9127)   
![2 ВМ](https://github.com/user-attachments/assets/bf53c455-7e79-4f94-af9a-09cc839cc268) 
