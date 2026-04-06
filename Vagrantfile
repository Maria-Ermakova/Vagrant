ENV['VAGRANT_SERVER_URL'] = 'https://vagrant.elab.pro'

Vagrant.configure("2") do |config|
  # Ubuntu 22.04
  config.vm.define "ubuntu22" do |srv|
    srv.vm.box = "ubuntu/22.04"
    srv.vm.provider "virtualbox" do |vb|
      vb.memory = 1024
      vb.cpus = 1
      vb.name = "ubuntu_22.04"
      vb.customize ['modifyvm', :id, '--audio', 'none']
    end

    # Синхронизация папок
    srv.vm.synced_folder "./", "/vagrant"

    # Подключение диска
    srv.vm.disk :disk, size: "1GB", name: "disk1"
    srv.vm.disk :disk, size: "1GB", name: "disk2"

    # Проброс порта для HTTP (будет доступен по localhost:8080)
    srv.vm.network(:forwarded_port,
                    guest: 80,
                    host: 8080,
                    host_ip: "127.0.0.1")

    # Приватная сеть в той же подсети, что и virbr0 на хосте (192.168.122.0/24)
    srv.vm.network(:private_network,
                   ip: "192.168.56.11",
                   auto_config: true)

    # Provisioning - установка Apache
    srv.vm.provision "shell", inline: <<-SHELL
      # Обновление пакетов
      sudo apt update
      
      # Установка Apache
      sudo apt install -y apache2
          
      # Запуск Apache
      sudo systemctl start apache2

      # Форматирование дисков в ext4
      echo "Форматирование /dev/sdc..."
      sudo mkfs.ext4 -F /dev/sdc
      
      echo "Форматирование /dev/sdd..."
      sudo mkfs.ext4 -F /dev/sdd
      
      # Создание точек монтирования
      echo "Создание точек монтирования..."
      sudo mkdir -p /mnt/disk1
      sudo mkdir -p /mnt/disk2
      
      # Получение UUID дисков
      UUID1=$(sudo blkid -s UUID -o value /dev/sdc)
      UUID2=$(sudo blkid -s UUID -o value /dev/sdd)
      
      echo "UUID для /dev/sdc: $UUID1"
      echo "UUID для /dev/sdd: $UUID2"
      
      # Добавление записей в /etc/fstab
      # Проверяем, нет ли уже таких записей, и добавляем при необходимости
      if ! grep -q "$UUID1" /etc/fstab; then
        echo "Добавление /dev/sdc в /etc/fstab..."
        echo "UUID=$UUID1 /mnt/disk1 ext4 defaults 0 2" | sudo tee -a /etc/fstab
      else
        echo "Запись для /dev/sdc уже есть в /etc/fstab"
      fi
      
      if ! grep -q "$UUID2" /etc/fstab; then
        echo "Добавление /dev/sdd в /etc/fstab..."
        echo "UUID=$UUID2 /mnt/disk2 ext4 defaults 0 2" | sudo tee -a /etc/fstab
      else
        echo "Запись для /dev/sdd уже есть в /etc/fstab"
      fi
      
      # Монтирование дисков
      echo "Монтирование дисков..."
      sudo mount /mnt/disk1
      sudo mount /mnt/disk2
      
      # Проверка монтирования
      echo "============================================"
      echo "Результат монтирования:"
      df -h | grep -E "(disk1|disk2)"
      echo "============================================"
      
      # Создание тестовых файлов (для проверки)
      echo "Тестовый файл на disk1" | sudo tee /mnt/disk1/test1.txt
      echo "Тестовый файл на disk2" | sudo tee /mnt/disk2/test2.txt
      
      echo "Настройка дисков завершена!"
    SHELL
  end
end
