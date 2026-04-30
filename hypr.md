ver os erros no term
hyprctl configerrors

LISTAR AS PARTICOES NO TERMINAL, CRIE UM ALIAS

╭─moacir@localhost ~ 
╰─$ lsblk 
NAME   MAJ:MIN RM   SIZE RO TYPE MOUNTPOINTS
sda      8:0    0 931.5G  0 disk 
├─sda1   8:1    0   300M  0 part 
├─sda2   8:2    0  89.4G  0 part /
├─sda3   8:3    0 126.2G  0 part /run/media/moacir/void-novo
├─sda4   8:4    0 158.3G  0 part 
├─sda5   8:5    0 534.5G  0 part /run/media/moacir/trans
└─sda7   8:7    0   6.1G  0 part [SWAP]
sdb      8:16   0 465.8G  0 disk 
├─sdb1   8:17   0   100M  0 part 
├─sdb2   8:18   0    16M  0 part 
├─sdb3   8:19   0 464.9G  0 part 
└─sdb4   8:20   0   726M  0 part 
╭─moacir@localhost ~ 
╰─$ lsblk -f
NAME   FSTYPE FSVER LABEL     UUID                                 FSAVAIL FSUSE% MOUNTPOINTS
sda                                                                               
├─sda1 vfat   FAT32           167A-4A68                                           
├─sda2 btrfs                  3d949dfb-48b7-43d4-8174-8c88b3c8265d     30G    64% /
├─sda3 btrfs        void-novo da892cd6-e970-44b8-986a-c43f3a749c22    5.4G    95% /run/media/moacir/void-novo
├─sda4 btrfs        gentoo    99784a5c-48fd-412b-8bd1-b9f1f64ddd56                
├─sda5 ntfs         trans     69C45510425F1338                        1.5G   100% /run/media/moacir/trans
└─sda7 swap   1               c257d5c0-f8fe-4004-a5df-b2b09e28ca0b                [SWAP]
sdb                                                                               
├─sdb1 vfat   FAT32           566F-A41F                                           
├─sdb2                                                                            
├─sdb3 ntfs                   8CEC715EEC71440C                                    
└─sdb4 ntfs                   483E175B3E17417C                                    
╭─moacir@localhost ~ 
╰─$ lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT
NAME     SIZE TYPE FSTYPE MOUNTPOINT
sda    931.5G disk        
├─sda1   300M part vfat   
├─sda2  89.4G part btrfs  /
├─sda3 126.2G part btrfs  /run/media/moacir/void-novo
├─sda4 158.3G part btrfs  
├─sda5 534.5G part ntfs   /run/media/moacir/trans
└─sda7   6.1G part swap   [SWAP]
sdb    465.8G disk        
├─sdb1   100M part vfat   
├─sdb2    16M part        
├─sdb3 464.9G part ntfs   
└─sdb4   726M part ntfs   
╭─moacir@localhost ~ 
╰─$ lsblk -o NAME,SIZE,TYPE,FSTYPE,MOUNTPOINT --color=always
lsblk: unrecognized option '--color=always'
Try 'lsblk --help' for more information.
╭─moacir@localhost ~ 
╰─$ lsblk --help                                            

Usage:
 lsblk [options] [<device> ...]

List information about block devices.

Options:
 -A, --noempty        don't print empty devices
 -D, --discard        print discard capabilities
 -E, --dedup <column> de-duplicate output by <column>
 -I, --include <list> show only devices with specified major numbers
 -J, --json           use JSON output format
 -M, --merge          group parents of sub-trees (RAIDs, Multi-path)
 -O, --output-all     output all columns
 -P, --pairs          use key="value" output format
 -Q, --filter <expr>  print only lines matching the expression
     --highlight <expr> colorize lines matching the expression
     --ct-filter <expr> restrict the next counter
     --ct <name>[:<param>[:<func>]] define a custom counter
 -S, --scsi           output info about SCSI devices
 -N, --nvme           output info about NVMe devices
 -v, --virtio         output info about virtio devices
 -T, --tree[=<column>] use tree format output
 -a, --all            print all devices
 -b, --bytes          print SIZE in bytes instead of a human-readable format
 -d, --nodeps         don't print slaves or holders
 -e, --exclude <list> exclude devices by major number (default: RAM disks)
 -f, --fs             output info about filesystems
 -i, --ascii          use ascii characters only
 -l, --list           use list format output
 -m, --perms          output info about permissions
 -n, --noheadings     don't print headings
 -o, --output <list>  output columns (see --list-columns)
 -p, --paths          print complete device path
 -r, --raw            use raw output format
 -s, --inverse        inverse dependencies
 -t, --topology       output info about topology
 -w, --width <num>    specifies output width as number of characters
 -x, --sort <column>  sort output by <column>
 -y, --shell          use column names that can be used as shell variables
 -z, --zoned          print zone related information
     --sysroot <dir>  use specified directory as system root
     --properties-by <list>
                      methods used to gather data (default: file,udev,blkid)

 -H, --list-columns   list the available columns
 -h, --help           display this help
 -V, --version        display version

For more details see lsblk(8).

