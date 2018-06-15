# Unikraft Hackathon

## Repo contents
This repo contains a bunch of scripts and config files for helping out when building, running and debugging Unikraft VMs.
* `scripts/`

## Testing Infrastructure
- `xen-guest`, `kvm-guest`
- IP ask the organizers

## Cloning repo
A Unikraft VM is based on the Unikraft core, its external libraries and the application code. A common project setup would group the applications and libraries in directories on the same level as the Unikraft core tree:
```
my-unikraft-project
├── apps
│   ├── daytime
│   ├── echo-tcp
│   ├── echo-udp
│   └── helloworld
├── libs
│   ├── lwip
│   └── newlib
└── unikraft
```
You can use the `unikraft-clone-repos.sh` script in order to create the starting project structure. The script clones the core repo, newlib and the `helloworld` application.
```
$ unikraft-clone-repos.sh my-unikraft-project
```

## Building
Before building, one should configure the target application by running `make menuconfig`. Unikraft uses the same configuration system as the Linux kernel (KConfig). For now we will build only for Xen and KVM platforms.

TODO Config.uk, Makefile, Makefile.uk
TODO add stable Unikraft config

## Running

### KVM
Do make sure you have `qemu-system` installed on your system. A simple Qemu command for running would look like this
```
$ qemu-system-x86_64 -enable-kvm -nographic -device isa-debug-exit -kernel <path-to-kvm-kernel>
```
You can use and extend the `start-qemu.sh` script for running Qemu when more complex setups are required (e.g. running with several different devices). For example, if you want to use one network device you should also give the interface name and MAC address as parameters. At the end you can add custom Qemu parameters:
```
$ start-qemu.sh <path-to-kvm-kernel> qemuif0 aa:bb:cc:00:00:01 -append "my application parameters" 
```
#### Networking setup
When using network devices, one should setup the bridge which will be used for connecting the VM network interfaces before running the VM. You can use the `setup-bridge.sh` script to create a bridge named `qemubr` and to configure the host IP on 10.0.0.1. Feel free to change the values in `config.sh` script if other configuration is desired.
```
$ setup-bridge.sh start
```

### Xen
TODO

## Debugging

### KVM

### Xen

## Starting projects
### Daytime
### Echo TCP & UDP
### HTTP server
