```bash
vagrant init ubuntu/trusty64
vagrant up
vagrant up --provision
vagrant provision

vagrant ssh

# restart for every config changes
vagrant reload

# Stop and destroy
vagrant halt
vagrant destroy
```

# Inside Vagrant
```bash
lscpu

vmstat -s
```
## To know vRam

```
lspci -v -s 00:02.00
```


# Enable GUI for VM
```ruby
config.vm.provider "virtualbox" do |vb|
  #   # Display the VirtualBox GUI when booting the machine
  vb.gui = true
  #
  #   # Customize the amount of memory on the VM:
  vb.memory = "1024"
  vb.cpus = 2
  vb.customize ["modifyvm", :id, "--vram", "16"]
end
```