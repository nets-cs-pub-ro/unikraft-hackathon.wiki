## Repository contents
This repository contains a bunch of scripts and config files for helping out when building, running and debugging Unikraft VMs.
* `http-server-example/` - an HTTP server example which may be used for the last proposed application
* `scripts/` - helper scripts for running the VMs

## Testing Infrastructure
In order to run Unikraft, you would need one machine for KVM and one for Xen.
- For Xen use `ssh xen-guest@<host>`
- For KVM use `ssh kvm-guest@<host>`

Please ask the hackathon staff for host addresses.

## Cloning Unikraft repositories
A Unikraft VM is based on the Unikraft core, its external libraries and the application code. A common project setup would group the applications and libraries in directories on the same level as the Unikraft core tree:
```bash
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
You can use the `unikraft-clone-repos.sh` script in order to create the starting project structure. The script clones the core repository, `newlib`, `lwip` and the `helloworld` application.
```bash
$ unikraft-clone-repos.sh my-unikraft-project
```

## Building
Before building, one should configure the target application by running `make menuconfig`. Unikraft uses the same configuration system as the Linux kernel (KConfig). For now we will build only for Xen and KVM platforms.

TODO Config.uk, Makefile, Makefile.uk

```
my-first-app
├── build
├── Config.uk
├── main.c
├── Makefile
└── Makefile.uk
```

TODO add stable Unikraft config

## Running

### KVM
Please make sure you have `qemu-system` installed on your Linux system. A simple Qemu command for running would look like this:
```bash
$ qemu-system-x86_64 -enable-kvm -nographic -device isa-debug-exit -kernel <path-to-kvm-kernel>
```
You can use and extend the `start-qemu.sh` script for running Qemu when more complex setups are required (e.g. running with several different devices). For example, if you want to use a network device you should also give the interface name and MAC address as parameters. At the end of the command you can add custom Qemu parameters:
```bash
$ start-qemu.sh <path-to-kvm-kernel> qemuif0 aa:bb:cc:00:00:01 -append "my application parameters" 
```

#### Networking setup
When using network devices, one should setup the bridge which will be used for connecting the VM network interfaces before running the VM. You can use the `setup-bridge.sh` script to create a bridge named `qemubr` and to configure the host IP on 10.0.0.1. Feel free to change the values in `config.sh` script if other configuration is desired.
```bash
$ setup-bridge.sh start
```
#### DHCP setup
There is a lightweight script to help setup a DHCP server on the bridge interface.
It written with Ubuntu/Debian in mind and configures the isc-dhcp-server package with a basic setup.
Feel free to change IP ranges and other config parameters to suit your setup and use-case.

### Xen
TODO

## Debugging
Debugging a VM involves the same steps as when debugging an application remotely. With support from both hypervisor and toolstack (Qemu on KVM, `xl` on Xen), a GDB server attaches to the VM which is in the paused state after creation. Next, the GDB debugger must connect to the GDB server and unpause the VM using the `continue` command. [Here](http://unikraft.org/developers-debugging.html) you can find detailed information about the debugging steps. Please note that on KVM there are some issues.

### KVM
Unfortunately, we encountered different behaviors when debugging with GDB, depending on the GDB versions that were used. A fast hackish solution would be to add a busy waiting loop in the code which checks the value of flag that would be reset after connecting with GDB to the VM.
TODO waiting loop, put patch

### Xen
TODO try gdb server on xen machine

## Starting applications
In order to understand the challenges raised by development and integration of new applications and libraries, we propose the following applications. A good approach would be to first write the application for Linux and then trying to port it for Unikraft using the `helloworld` application as an example of how to add the Config and Makefiles.

TODO change branches

### Dependencies
The `helloworld` application uses a very minimalistic `libc` implementation called [`nolibc`](https://github.com/nets-cs-pub-ro/unikraft/tree/hackathon/lib/nolibc), which is an _internal_ Unikraft library. For the next applications, you will be using an alternative `libc` implementation called [`Newlib`](https://github.com/nets-cs-pub-ro/unikraft-lib-newlib/tree/hackathon), which is an _external_ Unikraft library. More info about `Newlib` on [Wikipedia](https://en.wikipedia.org/wiki/Newlib).

The applications will also need a networking stack implementation in order to enable proper connectivity. For this you will use [`lwip`](https://github.com/nets-cs-pub-ro/unikraft-lib-lwip/tree/hackathon), also an _external_ Unikraft library. More info about `lwip` on [Wikipedia](https://en.wikipedia.org/wiki/LwIP).

You will need to change the Makefile of your application in order to provide the paths for the required libraries:
```diff
diff --git a/Makefile b/Makefile
--- a/Makefile
+++ b/Makefile
@@ -1,6 +1,6 @@
 UK_ROOT ?= $(PWD)/../../unikraft
 UK_LIBS ?= $(PWD)/../../libs
-LIBS :=
+LIBS := $(UK_LIBS)/newlib:$(UK_LIBS)/lwip

 all:
        @make -C $(UK_ROOT) A=$(PWD) L=$(LIBS)
```

### 1. TCP server
A simple TCP server running on port 13 which sends a "Hello World!" message on each connection. Testing command:
```bash
$ nc <VM server IP> 13
Hello World!
```

### 2. Echo UDP/TCP client & server
A server which either prints or sends back the same message it receives from another Unikraft VM acting as client. Testing scenario example:
```bash
# Starting the server
$ start-qemu.sh <path-to-kvm-kernel> qemuif-server aa:bb:cc:00:00:01 -append "app=server" 

# Starting the client
$ start-qemu.sh <path-to-kvm-kernel> qemuif-client aa:bb:cc:00:00:02 -append "app=client msg='Hello World'" 
```

### 3. HTTP server
A HTTP server that replies with simple messages. You may use the example in `http-server-example/` as a starting point.

```bash
# Starting the server
$ start-qemu.sh <path-to-kvm-kernel> qemuif aa:bb:cc:00:00:01 -append "port=8080" 

# Sending a HTTP request
$ wget http://<VM server IP>:8080
```
TODO remove getsockaddr, add parser example