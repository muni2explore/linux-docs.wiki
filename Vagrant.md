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

[Vagrant Setup Documents](https://gist.github.com/dergachev/3866825)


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

## List box
```
vagrant list

# create new box
vagrant package --vagrantfile vagrant_file/Vagrantfile --output node_dev_env.box

# add newly created boxes to vagrant cache
vagrant box add npde_dev_env node_dev_env.box
```

## Take Snapshot

```
vagrant snapshot save SNAP_NAME

vagrant snapshot list

vagrant snapshot restore pre_provision --no-provision
```

## Suspend & Resume

```
vagrant suspend

vagrant resume
```