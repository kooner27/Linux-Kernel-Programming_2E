# ch4/helloworld_lkm/Makefile
# Simplest kernel module Makefile

PWD   := $(shell pwd)
# KDIR  := /lib/modules/$(shell uname -r)/build/
# KDIR := /home/k/code/linux/kbuild/min
KDIR := /lib/modules/6.18.0-virtme/build/
obj-m += helloworld_lkm.o

all:
	make -C $(KDIR) M=$(PWD) modules
install:
	make -C $(KDIR) M=$(PWD) modules_install
clean:
	make -C $(KDIR) M=$(PWD) clean

