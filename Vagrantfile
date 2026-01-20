Vagrant.configure("2") do |config|
  config.vm.box = "debian/bookworm64"

  # Redirección de puertos
  config.vm.network "forwarded_port",
    guest: 8000,
    host: 5001,
    auto_correct: true

  config.vm.hostname = "flask-server"
end

