Vagrant.configure("2") do |config|
  config.vm.box = "centos/stream9"
  config.vm.box_version = "20260309.0"
  config.ssh.verify_host_key = false

  #ОСНОВНОЙ СКРИПТ
  $security_hardening = <<-SHELL
    set -e
    
    echo ">>> [1/6] Создание пользователя neoflex..."
    if ! id "neoflex" &>/dev/null; then
        useradd -m -s /bin/bash neoflex
        echo "neoflex:neoflex" | chpasswd
    fi
    
    echo ">>> [2/6] Настройка sudo..."
    usermod -aG wheel neoflex
    
    echo ">>> [3/6] Генерация SSH ключей..."
    if [ ! -f /home/neoflex/.ssh/id_rsa ]; then
        sudo -u neoflex mkdir -p /home/neoflex/.ssh
        sudo -u neoflex ssh-keygen -t rsa -b 4096 -f /home/neoflex/.ssh/id_rsa -N "" -q
        sudo -u neoflex cp /home/neoflex/.ssh/id_rsa.pub /home/neoflex/.ssh/authorized_keys
        chmod 700 /home/neoflex/.ssh
        chmod 600 /home/neoflex/.ssh/authorized_keys
        chown -R neoflex:neoflex /home/neoflex/.ssh
    fi
    
    echo ">>> [4/6] Настройка SSHD..."
    SSH_CONFIG="/etc/ssh/sshd_config"
    cp -n $SSH_CONFIG $SSH_CONFIG.bak
    
    sed -i 's/^#*Port .*/Port 2222/' $SSH_CONFIG
    sed -i 's/^#*PermitRootLogin .*/PermitRootLogin no/' $SSH_CONFIG
    sed -i 's/^#*PasswordAuthentication .*/PasswordAuthentication no/' $SSH_CONFIG
    sed -i 's/^#*ChallengeResponseAuthentication .*/ChallengeResponseAuthentication no/' $SSH_CONFIG
    grep -q "^Port 2222" $SSH_CONFIG || echo "Port 2222" >> $SSH_CONFIG
    
    echo ">>> [5/6] Firewall и SELinux..."
    systemctl enable firewalld
    systemctl start firewalld
    firewall-cmd --permanent --add-port=2222/tcp
    firewall-cmd --reload
    
    if command -v semanage &>/dev/null; then
        semanage port -a -t ssh_port_t -p tcp 2222 2>/dev/null || \
        semanage port -m -t ssh_port_t -p tcp 2222 2>/dev/null || true
    fi
    
    echo ">>> [6/6] Перезапуск SSH..."
    sshd -t && systemctl restart sshd || echo "WARNING: sshd config test failed!"
    
    echo ">>> Security hardening completed!"
  SHELL

  #СКРИПТ УСТАНОВКИ GUI 
  $gui_install = <<-SHELL
    set -e
    
    echo ">>> [1/4] Установка графической среды GNOME..."
    dnf groupinstall "Server with GUI" -y
    
    echo ">>> [2/4] Установка дополнительных пакетов..."
    dnf install -y gnome-terminal gnome-tweaks vim nano wget curl
    
    echo ">>> [3/4] Включение графического режима..."
    systemctl set-default graphical.target
    
    echo ">>> [4/4] Настройка автологина для neoflex..."
    mkdir -p /etc/gdm3
    cat >> /etc/gdm3/custom.conf << EOF
[daemon]
AutomaticLoginEnable=true
AutomaticLogin=neoflex
EOF
    
    echo ">>> GUI установлен! Перезагрузитесь для запуска."
  SHELL

  #ВМ: MAIN
  config.vm.define "main" do |main|
    main.vm.hostname = "main"
    main.vm.network "public_network", bridge: nil, type: "dhcp"
    main.vm.network "forwarded_port", guest: 2222, host: 2222, id: "ssh_main", auto_correct: false
    
    main.vm.disk :disk, size: "10GB", primary: true
    
    main.vm.provider "virtualbox" do |v|
      v.memory = 4096
      v.cpus = 2
      v.gui = true
      
      v.customize ["modifyvm", :id, "--graphicscontroller", "vmsvga"]
      v.customize ["modifyvm", :id, "--vram", "128"]
      v.customize ["modifyvm", :id, "--accelerate3d", "on"]
    end
    
    main.vm.provision "shell", inline: $security_hardening
    main.vm.provision "shell", inline: $gui_install
  end

  #ВМ: INFRA
  config.vm.define "infra" do |infra|
    infra.vm.hostname = "infra"
    infra.vm.network "public_network", bridge: nil, type: "dhcp"
    infra.vm.network "forwarded_port", guest: 2222, host: 2223, id: "ssh_infra", auto_correct: false
    
    infra.vm.network "forwarded_port", guest: 80, host: 8080, id: "go_prod"
    infra.vm.network "forwarded_port", guest: 9001, host: 9001, id: "go_dev"
    infra.vm.network "forwarded_port", guest: 8080, host: 8081, id: "tomcat"
    infra.vm.network "forwarded_port", guest: 5433, host: 5433, id: "postgres"

    infra.vm.disk :disk, size: "10GB", primary: true
    
    infra.vm.provider "virtualbox" do |v|
      v.memory = 2048
      v.cpus = 2
      v.gui = true
      v.customize ["modifyvm", :id, "--graphicscontroller", "vmsvga"]
      v.customize ["modifyvm", :id, "--vram", "64"]
      v.customize ["modifyvm", :id, "--accelerate3d", "on"]
    end
    
    #infra.vm.provision "shell", inline: $security_hardening
    infra.vm.provision "shell", inline: $gui_install
    

    infra.vm.provision "ansible" do |ansible|
      ansible.playbook = "ansible/playbook.yml"
      ansible.verbose = "vv"
      ansible.limit = "all"
    end
  end

end