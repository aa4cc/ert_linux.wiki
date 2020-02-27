# MZ_APO - Education Board for CTU FEE Computer Architectures Course

Setup Matlab/Simulink for Xilinx Zynq platform:

```
cd ~
mkdir -p ~/matlab/toolbox
mkdir -p ~/matlab/projects
cd ~/matlab/toolbox
git clone git://github.com/aa4cc/ert_linux.git
```

Create file `~/matlab/startup.m`:

```
function startup(AddRem)
disp 'Executiong local setup stript ~/matlab/startup.m'
restoredefaultpath
[matlab_startup_dir, matlab_startup_filename, matlab_startup_dir_ext] = fileparts(mfilename('fullpath'));
addpath(fullfile(matlab_startup_dir, 'toolbox/ert_linux/ert_linux'));
```
Clone RT examples:

```
cd ~/matlab/projects
git clone git://github.com/ppisa/rpi-rt-control.git
```

Connect to target over serial port
```
tio -b 115200 /dev/ttyUSB0
```
Find device IP address.

Add SSH private key for MZ_APO board

```
ssh-add  /opt/zynq/ssh-connect/mzapo-root-key
```

Try SSH connection

```
ssh root@192.168.202.xx
```
Reconfigure FPGA device on target, for example to reconfigure for 3-phase motor driver use

```
cd /opt/zynq/upbit/
/upbit /opt/zynq/upbit/bitstream-update.dtbo /opt/zynq/upbit/systems/system-pmsm.bit.bin
```
