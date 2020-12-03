To develop on a certain tag/older version (Ubuntu 18.04 LTS):

### Clone/download the source code.

`git clone https://github.com/PX4/Firmware.git Firmware`

### Checkout the required version

`cd Firmware`

`git checkout v1.10.2`

### Update submodules

`git submodule update --init --recursive`

### Run setup script
`bash ./Tools/setup/ubuntu.sh

This step should be done **after** checking out the needed version. 

Last updated: 03/12/2020