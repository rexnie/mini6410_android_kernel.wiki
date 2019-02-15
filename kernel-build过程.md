
Documentation/kbuild目录下包含一些官方说明文档，比较high-level，分类也不错。
makefiles.txt
编译kernel的所有Makefile可分为5个部分：
top Makefile
.config  在make *config后生成的配置结果，顶层的Makefile
arch/$(ARCH)/Makefile 
scripts/Makefile.*


Built-in object goals - obj-y
Example:
#drivers/mtd/Makefile
obj-$(CONFIG_MTD)               += mtd.o
mtd-y                           := mtdcore.o mtdsuper.o 
当CONFIG_MTD被配置为y时，kbuild会把mtdcore.o mtdsuper.o编译为一个模块，模块名为mtd.o。然后kbuild会把当前目录的所有obj-y定义的模块按照在他们makefile中的顺序通过调用"$(LD) -r" merge成一个built-in.o。然后上一层目录也根据built-in.o在Makefile中的顺序merge为一个更大的built-in.o。以此类推，top Makefile会built-in.o链接到vmlinux中。


Loadable module goals - obj-m
$(obj-m)指定了那些文件要编译成可加载模块。
Example:
#drivers/isdn/i4l/Makefile
obj-$(CONFIG_ISDN_PPP_BSDCOMP) += isdn_bsdcomp.o
当CONFIG_ISDN_PPP_BSDCOMP被配置为m时，kbuild会把isdn_bsdcomp.c编译为一个可加载模块,模块名为isdn_bsdcomp.o


7         Example:
 208                 #fs/ext2/Makefile
 209                 obj-$(CONFIG_EXT2_FS) += ext2.o
 210                 ext2-y := balloc.o dir.o file.o ialloc.o inode.o ioctl.o \                                                     
 211                           namei.o super.o symlink.o
 212                 ext2-$(CONFIG_EXT2_FS_XATTR) += xattr.o xattr_user.o \
 213                                                 xattr_trusted.o
当CONFIG_EXT2_FS被配置为m时，kbuild会编译多个文件（balloc.c,dir.c...），然后通过"$(LD) -r"把它们链接一个可加载模块ext2.o。当CONFIG_EXT2_FS_XATTR没有配置时，xattr*.c不编译，当配置为y时，也会链接到ext2.o

Library file goals - lib-y
 246         Example:
 247                 #arch/x86/lib/Makefile
 248                 lib-y    := delay.o
kbuild会基于delay.o创建一个库文件lib.a。lib-m的作用和lib-y是一样的。



kbuild.txt：
modules.order： 该文件记录了所有.ko模块（包括builtin模块和modular模块）在makefile中出现的顺序
modules.builtin： 该文件记录了所有builtin进内核的.ko模块
列出了大量的环境变量的作用

kconfig.txt：
make help  --列出所有用的目标，包括config target,generic target...,以及常用make选项,如V/O/C
列出了与‘*config’相关的KCONFIG_XXX环境变量的作用
在使用"make *config"一些帮助说明

kconfig-language.txt：
描述kconfig语法的，如何写Kconfig文件时可参看

modules.txt：
描述了如何编译一个外部模块，包括make 参数的说明，以及头文件如何包含等

#
make *config做了哪些事情
1. include $(srctree)/arch/$(SRCARCH)/Makefile
以arch/arm/Makefile为例，做了
* 加了些架构相关的flags,如大小端，MMU
* 选择用哪个版本的指令集“arch-$(CONFIG_CPU_32v7)”
* 定义变量，tune-$(CONFIG_CPU_ARM610)，优化处理器
指定机器目录 machine-$(CONFIG_ARCH_AAEC2000)
指定平台目录 plat-$(CONFIG_ARCH_MXC) 
2. 创建目录include/linux include/config

 486 init-y          := init/
 487 drivers-y       := drivers/ sound/ firmware/
 488 net-y           := net/
 489 libs-y          := lib/
 490 core-y          := usr/

 663 core-y          += kernel/ mm/ fs/ ipc/ security/ crypto/ crypto/                                                               
 664 
 665 vmlinux-dirs    := $(patsubst %/,%,$(filter %/, $(init-y) $(init-m) \
 666                      $(core-y) $(core-m) $(drivers-y) $(drivers-m) \
 667                      $(net-y) $(net-m) $(libs-y) $(libs-m)))
 668 
vmlinux-dirs 保存的是目录名，替换后的值为 init,
usr,kernel,mm,fs,ipc,security,crypto,crypto,   from core-y,
drivers,sound,firmware,
net lib
注意，init-m,core-m,driver-m,net-m,libs-m变量在当前的makefile都未定义。

 674 init-y          := $(patsubst %/, %/built-in.o, $(init-y))
 675 core-y          := $(patsubst %/, %/built-in.o, $(core-y))
 676 drivers-y       := $(patsubst %/, %/built-in.o, $(drivers-y))
 677 net-y           := $(patsubst %/, %/built-in.o, $(net-y))
把目录都转为对应目录中的built-in.o。如drivers-y最后为drivers/built-in.o sound/built-in.o firmware/built-in.o

 678 libs-y1         := $(patsubst %/, %/lib.a, $(libs-y))
 679 libs-y2         := $(patsubst %/, %/built-in.o, $(libs-y))
 680 libs-y          := $(libs-y1) $(libs-y2)



 709 vmlinux-init := $(head-y) $(init-y)
 710 vmlinux-main := $(core-y) $(libs-y) $(drivers-y) $(net-y)
 711 vmlinux-all  := $(vmlinux-init) $(vmlinux-main)
 712 vmlinux-lds  := arch/$(SRCARCH)/kernel/vmlinux.lds    

vmlinux: $(vmlinux-lds) $(vmlinux-init) $(vmlinux-main) vmlinux.o $(kallsyms.o) FORCE
综上，
vmlinux-init= arch/arm/kernel/head.o arch/arm/kernel/init_task.o init/built-in.o
vmlinux-main=usr/built-in.o,kernel/built-in.o,mm/built-in.o,fs/built-in.o,ipc/built-in.o,security/built-in.o,crypto/built-in.o,crypto/built-in.o,lib/lib.a,lib/built-in.o/built-in.o,drivers/built-in.o,sound/built-in.o,firmware/built-in.o,net/built-in.o
vmlinux=


mconf通过.config配置文件生成autoconf.h


scripts/Makefile.build分析
包含include/config/auto.conf，该文件定义

| 变量名 | 值 | 在哪设置 | 作用 | 备注 |
|--|--|--|--|--|
| MAKEFLAGS | += -rR  | Makefile | 不使用make隐含规则和变量。 |  |
|  | += --no-print-directory | Makefile  | 不打印“Entering directory ...” |  |
|  | += --include-dir=$(srctree) | Makefile  | 指定在源码根目录找 included Makefile |  |
| KBUILD_VERBOSE | 0 def | Makefile | make V=1时可把该变量置1,看详细编译log |  |
| KBUILD_CHECKSRC | 0 def | Makefile | make C=1/2可置该变量 |  |
| KBUILD_EXTMOD| 不定义 def | Makefile | 设置外部模块所在目录，通过“make M=dir”指定 | 也可通过老式命令指定“make ... SUBDIRS=$PWD” |
| KBUILD_OUTPUT | 不定义 def | Makefile | 指定编译输出目录，通过"make O=dir/to/store/output/files/"可设置该变量或在命令行直接定义环境变量KBUILD_OUTPUT|  |
| KBUILD_SRC | 不定义 def | Makefile | 定义KBUILD_SRC后，才会去尝试赋值KBUILD_OUTPUT  |  |
| srctree/src |  | Makefile | 源码树所在根目录 |  |
| objtree/obj |  | Makefile | 编译输出所在根目录 |  |
| src |  | 各级Makefile | 当前Makefile所在目录，这是个相对目录 |  |
| obj |  | 各级Makefile | 指向编译输出的目标所在目录，这是个相对目录 |  |
| SUBARCH/KBUILD_BUILDHOST | uname -m | Makefile | 编译主机的环境 |  |
| ARCH | ?= $(SUBARCH) def | Makefile | 目标架构，通过make ARCH=ia64指定 |  |
| SRCARCH | := $(ARCH) def | Makefile | 用于指定目标架构目录，如 arch/$(SRCARCH) |  |
| CROSS_COMPILE |  |  | 交叉编译器，通过make CROSS_COMPILE=ia64-linux-指定 |  |
| KCONFIG_CONFIG | ?= .config | Makefile |  |  |
| CONFIG_SHELL | /bin/bash | Makefile |  |  |
| HOSTCC/HOSTCXX | gcc/g++ | Makefile |  |  |
| HOSTCFLAGS/HOSTCXXFLAGS | Makefile |  |  |  |
| KBUILD_MODULES |  | Makefile | 1 if build modular |  |
| KBUILD_BUILTIN |  | Makefile | 1 if build built-in |  |
| AS/CC/... | = $(CROSS_COMPILE)as/gcc | Makefile | 指定目标AS/CC/LD及flags |  |
| LINUXINCLUDE |  |  |  |  |
| KERNELVERSION | 2.6.36 | Makefile | 定义了版本字符串 |  |
| build |  | scripts/Kbuild.include | 一般这样使用“$(MAKE) $(build)=dir”，展开后为$(MAKE) -f scripts/Makefile.build obj=dir|  |
| dot-config | 1 def | Makefile | 是否编译.config目标，如果命令行只包含这些目标(clean mrproper distclean cscope TAGS tags help %docs check% coccicheck include/linux/version.h headers_% kernelversion %src-pkg)，则dot-config置0 |  |
| config-targets | 0 def | Makefile | 如果命令行包含这些目标(config %config)则config-targets置1 | make *config时会置1 |
| mixed-targets | 0 def | Makefile | 如果命令行包含这些目标(config %config)，也包含其他的目标则mixed-targets置1 |  |
| KBUILD_DEFCONFIG | versatile_defconfig | arch/arm/Makefile | 当“make defconfig”时用 |  |
| KBUILD_KCONFIG |  |  |  |  |
| KBUILD_IMAGE | zImage | arch/arm/Makefile | 编译kernel时的一个默认目标 |  |
| vmlinux-alldirs |  | Makefile | 构成vmlinux的所有目录的列表，包含配置为-y,-m,-n的所有目录，格式如vmlinux-dirs |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |