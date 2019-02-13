


| 变量名 | 值 | 在哪设置 | 作用 | 备注 |
|--|--|--|--|--|
| MAKEFLAGS | MAKEFLAGS += -rR --no-print-directory | Makefile | 不使用make隐含规则和变量。不打印“Entering directory ...” |  |
| KBUILD_VERBOSE | 0 def |  | make V=1时可把该变量置1,看详细编译log |  |
| KBUILD_CHECKSRC | 0 def |  | make C=1/2可置该变量 |  |
| KBUILD_EXTMOD| 不定义 def |  | 设置外部模块所在目录，通过“make M=dir”指定 | 也可通过老式命令指定“make ... SUBDIRS=$PWD” |
| KBUILD_OUTPUT | 不定义 def |  | 指定编译输出目录，通过"make O=dir/to/store/output/files/"可设置该变量或在命令行直接定义环境变量KBUILD_OUTPUT|  |
| KBUILD_SRC | 不定义 def |  | 定义KBUILD_SRC后，才会去尝试赋值KBUILD_OUTPUT  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |
|  |  |  |  |  |