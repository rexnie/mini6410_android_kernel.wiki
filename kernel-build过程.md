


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
| srctree/src | := $(CURDIR) | Makefile | 源码所在目录 |  |
| objtree/obj | := $(CURDIR) | Makefile | 编译输出目录 |  |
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
| KERNELVERSION | 2.6.36 |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |