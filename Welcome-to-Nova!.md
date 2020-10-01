# Getting Started

### Linux/MacOS
1. Download the [latest release](https://github.com/sriharivishnu/Nova/releases) from Github releases 
2. Untar with `tar -xf nova-<latest-version>.tar.gz`
3. Configure for your system with `./configure`
4. Install to your system with `make install` (if permission denied, try `sudo make install`)
5. Run nova: `nova <filename>.nov` or `nova` to enter the shell
### Windows
Compiling/Building:
- **Option 1**: Use GNUWin32 to use make
- **Option 2**: Install make.exe from the GNU website
- **Option 3**: Install `chocolatey` and the run `choco install make`
- **Option 4**: Manually build all the source files by installing g++, and compiling all src files.

The steps in the Linux/MacOS section can now be followed