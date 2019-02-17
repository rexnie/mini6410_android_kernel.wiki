





内核入口 arch/arm/kernel/head.S
arch/arm/kernel/head-common.S
start_kernel init/main.c
kernel_init init/main.c
do_basic_setup init/main.c
driver_init drivers/base/init.c


arch/arm/Makefile

machine-y
machine-y      := s3c64xx
plat-y := samsung
TEXT_OFFSET := 0x00008000
MACHINE := arch/arm/mach-s3c64xx
MMUEXT :=

machdirs := arch/arm/mach-s3c64xx                                                                                                              
platdirs := arch/arm/plat-samsung



arch/arm/boot/Makefile
 #   ZRELADDR == virt_to_phys(PAGE_OFFSET + TEXT_OFFSET)
 #   PARAMS_PHYS must be within 4MB of ZRELADDR
 #   INITRD_PHYS must be in RAM
ZRELADDR := 0x50008000
PARAMS_PHYS := 0x50000100
INITRD_PHYS :=


arch/arm/kernel/head.S

`#define PHYS_OFFSET     UL(0x50000000)`
`#define CONFIG_PAGE_OFFSET 0xC0000000`



PAGE_OFFSET - the virtual address of the start of the kernel image
TASK_SIZE - the maximum size of a user space task.
TASK_UNMAPPED_BASE - the lower boundary of the mmap VM area

`#define PAGE_OFFSET             UL(CONFIG_PAGE_OFFSET)`
`#define TASK_SIZE               (UL(CONFIG_PAGE_OFFSET) - UL(0x01000000))`                                               
`#define TASK_UNMAPPED_BASE      (UL(CONFIG_PAGE_OFFSET) / 3)`

内核代码虚拟地址的开始
`#define KERNEL_RAM_VADDR        (PAGE_OFFSET + TEXT_OFFSET)`                                                        
内核代码物理地址的开始
`#define KERNEL_RAM_PADDR        (PHYS_OFFSET + TEXT_OFFSET)`
内核启动的时候的状态：
MMU = off, D-cache = off, I-cache = dont care, r0 = 0,
 r1 = machine nr, r2 = atags pointer
从cpu的协处理器读取processor id
根据processor id在.proc.info.init section中查找对应的结构
根据 r1中的 machine nr在.arch.info.init section中查找对应的结构
为内核建立初始的16k页表,swapper_pg_dir为页表的起始地址:KERNEL_RAM_VADDR-0x4000
使能MMU





arch/arm/kernel/vmlinux.lds.S
这是内核的链接文件定义了链接内核代码的方式
 
.proc.info.init     在这个section中使用汇编语言定义了支持的处理器type，是以struct proc_info_list结构组织的。Mini6410定义在  arch/arm/mm/proc-v6.S
.arch.info.init   在这个section中定义了支持的machine_type，是以struct machine_desc结构组织的. Mini6410定义在 arch/arm/mach-s3c64xx/mach-mini6410.c文件中使用宏MACHINE_START(MINI6410, "MINI6410")来定义的

#ch5 Boot Memory Allocator p113


Boot Memory Allocator是一个特殊的内存分配器，存在的目的就是分配内存去初始化physical page allocator，mem_init()会释放掉Boot Memory Allocator和它相关的数据结构

每个node存在一个bootmem_data结构
typedef struct bootmem_data {
        unsigned long node_min_pfn;
        unsigned long node_low_pfn;
        void *node_bootmem_map;
        unsigned long last_end_off;
        unsigned long hint_idx;
        struct list_head list;
} bootmem_data_t;



setup_arch arch/arm/kernel/setup.c


struct membank {
        unsigned long start;
        unsigned long size;
        unsigned int highmem;
};
struct meminfo {
        int nr_banks;
        struct membank bank[NR_BANKS];
};
struct meminfo meminfo;


uboot通过atag的形式传递结构化的数据给kernel
数据总是以ATAG_CORE开始，指示的是根文件系统所在的设备号
ATAG_MEM表示物理内存的start_addr/size,增加到meminfo.bank,可有多个ATAG_MEM
ATAG_CMDLINE传递字符串给kernel

struct memblock_property {
        u64 base;
        u64 size;
};

struct memblock_region {
        unsigned long cnt;
        u64 size;
        struct memblock_property region[MAX_MEMBLOCK_REGIONS+1];
};

struct memblock {
        unsigned long debug;
        u64 rmo_size;
        struct memblock_region memory;
        struct memblock_region reserved;
};

把meminfo.bank[i]插入到memblock.memory:
1.保持base升序排列，
2.如果新插入的内存和已经存在memblock.memory内存相邻，则合并

预留内存插入memblock.reserved:
1.保持base升序排列，
2.如果新插入的内存和已经存在memblock.reserved内存相邻，则合并
3.预留kernel image 所在空间 [_stext, _end - _stext],
4.预留初始的16k页表 所在空间 [swapper_pg_dir, 16K],


2053 MEMBLOCK configuration:
2054  rmo_size    = 0x0
2055  memory.size = 0x10000000
2056  memory.cnt  = 0x1
2057  memory[0x0]    0x0000000050000000 - 0x000000005fffffff, 0x10000000 bytes                                                      
2058  reserved.cnt  = 0x1
2059  reserved[0x0]  0x0000000050004000 - 0x00000000507b891f, 0x7b4920 bytes


bootmem_init arch/arm/mm/init.c



min_low_pfn This is the lowest PFN that is available in the system.
max_low_pfn This is the highest PFN that may be addressed by low memory
(ZONE_NORMAL).
highstart_pfn This is the PFN of the beginning of high memory (ZONE_HIGHMEM).
highend_pfn This is the last PFN in high memory.
max_pfn Finally, this is the last PFN available to the system.

paging_init arch/arm/kernel/setup.c
arch/arm/include/asm/pgtable.h


# pin config
## bootset
	sdboot: 
	OM1: 0
	OM2: 0
	OM3: 3.3
	OM4: 3.3

	nand boot:
	OM1: 0
	OM2: 0
	OM3: 0
	OM4: 0
	
	R29 NC
	R35 0
	OM0 =0
	
	SELNAND = 3.3
	R30 3.3
	R36 NC
	
	BOOT_EINT13 0
	BOOT_EINT14 0
	BOOT_EINT15 0

