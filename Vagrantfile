Vagrant.configure("2") do |config|
  config.vm.box = "debian/bookworm64"

  # Redireccionar el puerto 8000 del servidor al host
  config.vm.network "forwarded_port", guest: 8000, host: 8000

  # Nombre de la máquina
  config.vm.hostname = "flask-server"
end
