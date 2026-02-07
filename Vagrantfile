# -*- mode: ruby -*-
# vi: set ft=ruby :

Vagrant.configure("2") do |config|
  # Box base de Ubuntu 22.04 LTS
  config.vm.box = "bento/ubuntu-22.04"
  
  # Configuración de la máquina virtual
  config.vm.hostname = "wordpress-server"
  
  # Configuración de red - Puerto forwarding para acceder a WordPress
  config.vm.network "forwarded_port", guest: 80, host: 8080
  
  # Configuración de red privada (opcional, para acceso directo)
  config.vm.network "private_network", ip: "192.168.56.10"
  
  # Configuración de recursos de la VM
  config.vm.provider "virtualbox" do |vb|
    vb.name = "wordpress-ansible"
    vb.memory = "2048"
    vb.cpus = 2
  end
  #Instalacion de ansible
  config.vm.provision "shell", inline: <<-SHELL
    apt-get  update
    apt install software-properties-common
    add-apt-repository --yes --update ppa:ansible/ansible
    apt install ansible --yes
  SHELL

  # Provisioning con Ansible
  config.vm.provision "ansible" do |ansible|
    ansible.playbook = "provisioning/playbook.yml"
    ansible.verbose = "v"
    ansible.extra_vars = {
      ansible_python_interpreter: "/usr/bin/python3"
    }
  end
end
