Vagrant.configure("2") do |config|
  config.vm.box = "ubuntu/focal64"
  config.vm.hostname = "web"

  # Puertos publicados para acceder desde Windows
  config.vm.network "forwarded_port", guest: 80, host: 8080     # Nginx
  config.vm.network "forwarded_port", guest: 9090, host: 9090   # Prometheus
  config.vm.network "forwarded_port", guest: 3000, host: 3000   # Grafana

  # Sincronizar carpeta para copiar el sitio y configs
  config.vm.synced_folder "./ansible/files/sitio", "/var/www/html", owner: "www-data", group: "www-data"
  config.vm.synced_folder "./ansible/files", "/tmp/files"

  # Recursos mínimos
  config.vm.provider "virtualbox" do |vb|
    vb.name = "so-web-final"
    vb.memory = 2048
    vb.cpus = 2
  end

  # Aprovisionamiento con Ansible dentro de la VM (ansible_local)
  config.vm.provision "ansible_local" do |ansible|
    ansible.playbook = "ansible/playbook.yml"
    ansible.inventory_path = "ansible/inventory.ini"
    ansible.become = true
  end
end
