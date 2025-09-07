# Essential Linux Commands [+100] - Tổng Hợp Chi Tiết

## Mục Lục
1. [File Operations](#1-file-operations)
2. [Directory Operations](#2-directory-operations)
3. [Process Operations](#3-process-operations)
4. [File Permissions](#4-file-permissions)
5. [Networking](#5-networking)
6. [Archives and Compression](#6-archives-and-compression)
7. [Text Processing](#7-text-processing)
8. [Disk Usage](#8-disk-usage)
9. [System Info](#9-system-info)
10. [Search and Find](#10-search-and-find)
11. [Compression / Archives](#11-compression--archives)
12. [Environment Variables](#12-environment-variables)
13. [Job Scheduling (Cron Jobs)](#13-job-scheduling-cron-jobs)
14. [Package Installations](#14-package-installations)
15. [Shell Scripting](#15-shell-scripting)
16. [System Monitoring and Performance](#16-system-monitoring-and-performance)
17. [Version Control (Git)](#17-version-control-git)
18. [Others](#18-others)

---

## 1. File Operations

### `ls` - List Files and Directories
```bash
ls                    # Lists all files and directories in the present working directory
ls -R                 # Lists files in sub-directories as well
ls -a                 # Shows hidden files
ls -al                # Lists files and directories with detailed information like permissions, size, owner, etc.
```

### `cd` - Change Directory
```bash
cd directoryname      # Changes the directory
cd ..                 # Moves one level up
```

### `pwd` - Print Working Directory
```bash
pwd                   # Displays the present working directory
```

### `cat` - Create and Display Files
```bash
cat > filename        # Creates a new file
cat filename          # Displays the file content
cat file1 file2 > file3  # Joins two files (file1 and file2) and stores the output in a new file (file3)
```

### `touch` - Create or Modify Files
```bash
touch filename        # Creates or modifies a file
```

### `rm` - Remove Files
```bash
rm filename           # Deletes a file
```

### `cp` - Copy Files
```bash
cp source destination # Copies files from the source path to the destination path
```

### `mv` - Move Files
```bash
mv source destination # Moves files from the source path to the destination path
```

### `find` - Find Files
```bash
find / -name filename # Finds a file or a directory by its name starting from root
```

### `file` - Determine File Type
```bash
file filename         # Determines the file type
```

### `less` - View File Content
```bash
less filename         # Views the file content page by page
```

### `head` - View First Lines
```bash
head filename         # Views the first ten lines of a file
```

### `tail` - View Last Lines
```bash
tail filename         # Views the last ten lines of a file
```

### `lsof` - List Open Files
```bash
lsof                  # Shows which files are opened by which process
```

### `du` - Disk Usage
```bash
du -h --max-depth=1   # Shows the size of each directory. Use --max-depth=1 to limit the output to the current directory and its immediate children
```

### `fdisk` - Disk Partition
```bash
fdisk                 # Disk partition manipulation command
```

---

## 2. Directory Operations

### `mkdir` - Make Directory
```bash
mkdir directoryname   # Tạo một thư mục mới trong thư mục làm việc hiện tại
```

### `rmdir` - Remove Directory
```bash
rmdir directoryname   # Xóa một thư mục
```

### `cp` - Copy Directories
```bash
cp -r source destination  # Sao chép các thư mục một cách đệ quy
```

### `mv` - Rename Directory
```bash
mv olddir newdir      # Đổi tên thư mục
```

### `find` - Find Directory
```bash
find / -type d -name directoryname  # Tìm một thư mục bắt đầu từ thư mục gốc
```

---

## 3. Process Operations

### `ps` - Process Status
```bash
ps                    # Hiển thị các tiến trình đang hoạt động của bạn
```

### `top` - Display All Processes
```bash
top                   # Hiển thị tất cả các tiến trình đang chạy
```

### `kill` - Terminate Process
```bash
kill pid              # Kết thúc tiến trình với ID tiến trình (pid) đã cho
```

### `pkill` - Kill Process by Name
```bash
pkill name            # Kết thúc tiến trình với tên đã cho
```

### `bg` - Background Job
```bash
bg                    # Tiếp tục các công việc bị tạm dừng mà không đưa chúng ra tiền cảnh
```

### `fg` - Foreground Job
```bash
fg                    # Đưa công việc gần đây nhất ra tiền cảnh
fg n                  # Đưa công việc số n ra tiền cảnh
```

### `renice` - Change Process Priority
```bash
renice +n [pid]       # Thay đổi độ ưu tiên của một tiến trình đang chạy
```

### Redirection Commands
```bash
&>filename            # Chuyển hướng cả đầu ra chuẩn (stdout) và lỗi chuẩn (stderr) vào file filename
1>filename            # Chuyển hướng đầu ra chuẩn (stdout) vào file filename
2>filename            # Chuyển hướng lỗi chuẩn (stderr) vào file filename
```

---

## 4. File Permissions

### `chmod` - Change File Permissions
```bash
chmod octal filename  # Thay đổi quyền hạn của file sang dạng số octal, giá trị có thể từ 0 (không có quyền) đến 7 (toàn quyền)
```

### `chown` - Change File Ownership
```bash
chown ownername filename  # Thay đổi chủ sở hữu của file
```

### `chgrp` - Change Group Ownership
```bash
chgrp groupname filename  # Thay đổi nhóm sở hữu của file
```

---

## 5. Networking

### `ping` - Ping Host
```bash
ping host             # Ping a host and outputs results
```

### `whois` - Domain Information
```bash
whois domain          # Get whois information for domain
```

### `dig` - DNS Information
```bash
dig domain            # Get DNS information for domain
```

### `netstat` - Network Statistics
```bash
netstat -pnltu        # Display various network related information such as network connections, routing tables, interface statistics etc.
```

### `ifconfig` - Network Interface Configuration
```bash
ifconfig              # Displays IP addresses of all network interfaces
```

### `ssh` - Secure Shell
```bash
ssh user@host         # Remote login into the host as user
```

### `scp` - Secure Copy
```bash
scp                   # Transfers files between hosts over ssh
```

### `wget` - Download Files
```bash
wget url              # Download files from the web
```

### `curl` - Transfer Data
```bash
curl url              # Sends a request to a URL and returns the response
```

### `traceroute` - Trace Network Route
```bash
traceroute domain     # Prints the route that a packet takes to reach the domain
```

### `mtr` - Network Diagnostic Tool
```bash
mtr domain            # mtr combines the functionality of the traceroute and ping programs in a single network diagnostic tool
```

### `ss` - Socket Statistics
```bash
ss                    # Another utility to investigate sockets. It's a more modern alternative to netstat
```

### `nmap` - Network Scanner
```bash
nmap                  # Network exploration tool and security scanner
```

---

## 6. Archives and Compression

### `tar` - Archive Files
```bash
tar cf file.tar files     # Create a tar named file.tar containing files
tar xf file.tar           # Extract the files from file.tar
```

### `gzip` - Compress Files
```bash
gzip file                 # Compresses file and renames it to file.gz
gzip -d file.gz           # Decompresses file.gz back to file
```

### `zip` - Create ZIP Archive
```bash
zip -r file.zip files     # Create a zip archive named file.zip
unzip file.zip            # Extract the contents of a zip file
```

---

## 7. Text Processing

### `grep` - Search Text
```bash
grep pattern files        # Search for pattern in files
grep -r pattern dir       # Search recursively for pattern in dir
```

### `sed` - Stream Editor
```bash
sed 's/string1/string2/g' filename     # Replaces string1 with string2 in filename
sed -i 's/string1/string2/g' filename  # Replace string1 with string2 in filename. The -i option edits the file in-place
```

### `awk` - Text Processing
```bash
awk                     # A versatile programming language for working on files
```

### `cut` - Cut Fields
```bash
cut -d':' -f1 /etc/passwd  # Cut out the first field of each line in /etc/passwd, using colon as a field delimiter
```

### `diff` - Compare Files
```bash
diff file1 file2       # Compares two files and shows the differences
```

### `wc` - Word Count
```bash
wc filename            # Count lines, words, and characters in a file
```

### `echo` - Print Text
```bash
echo 'text'            # Prints text
```

### Pipe with grep
```bash
command | grep pattern # Pipe the output of command to grep for searching
```

---

## 8. Disk Usage

### `df` - Disk Free Space
```bash
df                     # Shows disk usage
df -h                  # Disk usage in human readable format
```

### `du` - Disk Usage
```bash
du                     # Shows directory space usage
du -sh                 # Disk usage of current directory in human readable format
```

### `free` - Memory Usage
```bash
free                   # Show memory and swap usage
free -m                # Show free and used memory in MB
```

### `whereis` - Locate Program
```bash
whereis app            # Show possible locations of app
```

### Disk Speed Testing
```bash
dd if=/dev/zero of=/tmp/output.img bs=8k count=256k  # Create a file of a specific size for testing disk speed
hdparm -Tt /dev/sda    # Measure the read speed of your hard drive
```

---

## 9. System Info

### `date` - Current Date and Time
```bash
date                   # Show the current date and time
```

### `cal` - Calendar
```bash
cal                    # Show this month's calendar
```

### `uptime` - System Uptime
```bash
uptime                 # Show current uptime
```

### `w` - Who is Online
```bash
w                      # Display who is online
```

### `whoami` - Current User
```bash
whoami                 # Who you are logged in as
```

### `uname` - Kernel Information
```bash
uname -a               # Show kernel information
```

---

## 10. Search and Find

### `locate` - Find Files by Name
```bash
locate filename        # Find a file by its name. The database updated by updatedb command
```

### `whereis` - Locate Program Files
```bash
whereis programname    # Locate the binary, source, and manual page files for a command
```

### `which` - Show Command Path
```bash
which commandname      # Shows the full path of (shell) commands
```

---

## 11. Compression / Archives

### `tar` - Create and Extract Archives
```bash
tar -cvf archive.tar dirname/     # Create a tar archive
tar -xvf archive.tar              # Extract a tar archive
tar -jcvf archive.tar.bz2 dirname/  # Create a compressed bz2 archive
tar -jxvf archive.tar.bz2         # Extract a bz2 archive
```

---

## 12. Environment Variables

### `env` - Display Environment Variables
```bash
env                    # Display all environment variables
```

### `echo` - Display Variable Value
```bash
echo $VARIABLE         # Display the value of an environment variable
```

### `export` - Set Environment Variable
```bash
export VARIABLE=value  # Set the value of an environment variable
```

### `alias` - Create Command Alias
```bash
alias new_command='old_command options'  # Create a new command that executes the old command with the specified options
```

### `PATH` - Environment Variable
```bash
echo $PATH             # Print the PATH environment variable
export PATH=$PATH:/new/path  # Add /new/path to the PATH
```

---

## 13. Job Scheduling (Cron Jobs)

### `crontab` - Manage Cron Jobs
```bash
crontab -l             # List all your cron jobs
crontab -e             # Edit your cron jobs
crontab -r             # Remove all your cron jobs
crontab -v             # Display the last time you edited your cron jobs
crontab file           # Install a cron job from a file
```

### `@reboot` - Startup Jobs
```bash
@reboot command        # Schedule a job to run at startup
```

---

## 14. Package Installations

### `apt-get` - Package Management (Ubuntu/Debian)
```bash
sudo apt-get update    # Updates package lists for upgrades
sudo apt-get upgrade   # Upgrades all upgradable packages
sudo apt-get install pkgname  # Installs a specified package (pkgname)
sudo apt-get remove pkgname   # Removes a specified package (pkgname)
```

### `pip` - Python Package Manager
```bash
pip install packagename        # Install a Python package
pip uninstall packagename      # Uninstall a Python package
pip freeze > requirements.txt  # Freeze the installed packages into a requirements file
pip install -r requirements.txt # Install packages from a requirements file
```

---

## 15. Shell Scripting

### Shebang Line
```bash
#!/bin/bash            # Shebang line to specify the script interpreter
```

### Script Arguments
```bash
$0, $1, ..., $9, ${10}, ${11}  # Script arguments
```

### Control Structures
```bash
if [condition]; then ... fi    # if statement in bash scripts
for i in {1..10}; do ... done  # for loop in bash scripts
while [condition]; do ... done # while loop in bash scripts
```

### Functions
```bash
function name() {...}  # Define a function
```

---

## 16. System Monitoring and Performance

### `iostat` - I/O Statistics
```bash
iostat                # Reports Central Processing Unit (CPU) statistics and input/output statistics for devices, partitions, and network filesystems
```

### `vmstat` - Virtual Memory Statistics
```bash
vmstat                # Reports information about processes, memory, paging, block IO, traps, disks, and CPU activity
```

### `htop` - Interactive Process Viewer
```bash
htop                  # An interactive process viewer for Unix systems. It's a more user-friendly alternative to top
```

---

## 17. Version Control (Git)

### Repository Management
```bash
git init              # Initializes a local Git repository
git clone url         # Creates a local copy of a remote repository
```

### File Operations
```bash
git add filename      # Adds a file to the staging area
git commit -m "Commit message"  # Commits changes with a message
git status            # Checks the status of the working directory
git rm filename       # Removes a file from version control
```

### Remote Operations
```bash
git pull              # Pulls latest changes from the remote repository
git push              # Pushes changes to the remote repository
```

### Branch Management
```bash
git branch            # Lists all local branches
git branch branchname # Creates a new branch
git checkout branchname # Switches to a branch
git merge branchname  # Merges a branch into the active branch
```

### Advanced Operations
```bash
git stash             # Stashes changes in a dirty working directory
git stash apply       # Applies changes from a stash
git log               # Views commit history
git reset             # Resets your HEAD pointer to a previous commit
git rebase            # Reapplies commits on top of another base tip
git revert            # Create a new commit that undoes all of the changes made in a particular commit, then apply it to the current branch
git cherry-pick commitID # Apply the changes introduced by some existing commits
```

---

## 18. Others

### Command Execution Patterns
```bash
command1 ; command2   # Runs command1 and then command2
command1 && command2  # Runs command2 if command1 is successful
command1 || command2  # Runs command2 if command1 is not successful
command &             # Runs a command in the background
```

### System Stress Testing
```bash
yes > /dev/null &     # Push a system to its limit
```

### ⚠️ Dangerous Commands (Handle with Care)
```bash
:(){:|:& };:          # A fork bomb - handle with care. Do not run this command on a production system
```

---

## Tips và Tricks

### Manual Pages
```bash
man command           # Get more information about each command (e.g. man ls)
```

### Command History
```bash
history               # View command history
!!                    # Run the last command
!n                    # Run command number n from history
```

### Tab Completion
- Nhấn `Tab` để tự động hoàn thành tên file/command

### Wildcards
- `*`: Match bất kỳ ký tự nào
- `?`: Match một ký tự
- `[abc]`: Match a, b, hoặc c
- `{a,b}`: Match a hoặc b

---

## Kết Luận

Đây là tổng hợp đầy đủ các Linux commands cơ bản và nâng cao dựa trên 8 ảnh bạn cung cấp. Tài liệu bao gồm hơn 100 commands được phân loại theo chức năng, giúp bạn dễ dàng tìm kiếm và sử dụng.

**Lưu ý quan trọng**:
- Luôn cẩn thận khi sử dụng các commands có thể ảnh hưởng đến hệ thống
- Sử dụng `man command` để xem hướng dẫn chi tiết cho bất kỳ command nào
- Không chạy các commands nguy hiểm như fork bomb trên hệ thống production

---

*Tài liệu này được tạo dựa trên 8 ảnh về Linux commands trong thư mục hiện tại.*