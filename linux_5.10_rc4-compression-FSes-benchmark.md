# Linux 5.10-rc4 benchmark matrix

**Testsuite**: erofs-openbenchmark  
**Testdata**: enwik9  
**Compression algorithm**: lz4

## X86 Laptop, HP-ZHAN-66-Pro-G1
**Processor**: Intel(R) Core(TM) i5-8250U CPU @ 1.60GHz  
**SSD**: INTEL SSDPEKKF360G7H (360 GB)  
**DDR**: Samsung M471A1K43CB1-CRC (8 GB)  
**OS Distribution**: Debian 10  
**Test environment**:  
Turbo Boost disabled  
scaling_governor = userspace, scaling_{min,max}_freq = 1801000

   FS type    | Sequential Read | 4K Random Read | 4K Random Read (9M, ~1/10) |
:-:           | :-:             | :-:            | :-:                        |
erofs_4k      |   755.2 MiB/s   |   60.14 MiB/s  |        26.02 MiB/s         |
ext4_4k       |     752 MiB/s   |   23.88 MiB/s  |        28.18 MiB/s         |
f2fs_16k      |   695.8 MiB/s   |    21.6 MiB/s  |        19.12 MiB/s         |
f2fs_128k     |     711 MiB/s   |    8.07 MiB/s  |         7.91 MiB/s         |
squashfs_4k   |    41.3 MiB/s   |     8.8 MiB/s  |         8.53 MiB/s (*)     |
squashfs_16k  |   93.44 MiB/s   |   37.34 MiB/s  |         9.36 MiB/s (*)     |
squashfs_128k |   266.4 MiB/s   |   263.6 MiB/s  |         9.99 MiB/s (*)     |

(*) FSes update occasionally, commit 93e72b3c612a ("squashfs: migrate from ll_rw_block usage to BIO")
causes rand9m regression with small block size configuration, but I'm not sure this is vital for squashfs
since it never cares about its small block sizes. Anyway, the reverted benchmark is also listed here:

   FS type    | 4K Random Read (9M, ~1/10) |
:-:           | :-:                        |
erofs_4k      |        26.02 MiB/s         |
squashfs_4k   |         18.1 MiB/s         |
squashfs_16k  |        16.92 MiB/s         |
squashfs_128k |         8.71 MiB/s         |

[RAW DATA](https://github.com/erofs/erofs-openbenchmark/wiki/results/linux-5.10-rc4/HP-ZHAN-66-Pro-G1)

## X86 Desktop PC
**CPU**: AMD Ryzen 5 3600 6-Core Processor (family: 0x17, model: 0x71, stepping: 0x0)  
**SSD**: Samsung SSD 970 PRO 512GB  
**DDR**: Kingston KHX3200C16D4/16GX * 2  
**OS Distribution**: Ubuntu 20.04 LTS  
**Test environment**:   
scaling_governor = userspace, scaling_{min,max}_freq = 3600000

   FS type    | Sequential Read | 4K Random Read | 4K Random Read (9M, ~1/10) |
:-:           | :-:             | :-:            | :-:                        |
erofs_4k      |  2260.2 MiB/s   |   122.8 MiB/s  |        56.46 MiB/s         |
ext4_4k       |  3002.8 MiB/s   |   68.72 MiB/s  |         67.7 MiB/s         |
f2fs_16k      |    1697 MiB/s   |   52.26 MiB/s  |        46.94 MiB/s         |
f2fs_128k     |    1353 MiB/s   |   22.96 MiB/s  |         22.5 MiB/s         |
squashfs_4k   |   59.32 MiB/s   |   22.32 MiB/s  |        20.76 MiB/s (*)     |
squashfs_16k  |   194.8 MiB/s   |   91.66 MiB/s  |        23.88 MiB/s (*)     |
squashfs_128k |     634 MiB/s   |   643.8 MiB/s  |        26.34 MiB/s (*)     |

(*) The same as above, therefore I did't test again.

[RAW DATA](https://github.com/erofs/erofs-openbenchmark/wiki/results/linux-5.10-rc4/PC)

