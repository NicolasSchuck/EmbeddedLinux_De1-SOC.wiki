## Previous Page

[Setting up Eclipse for Cross Development](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/wiki/Setting-up-Eclipse-for-Cross-Development)

### Introduction

First we are going to build a simple hardware module in Quartus Prime Light, which can be accessed via the "Lightweight HPS-to-FPGA bridge". Then the hardware is accessed by a console program which is generated with eclipse. 

The source files to this are available on pre-release [v.0.0.3](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/releases/tag/v0.0.3).

## GPIO Hardware Module

[gpio_test.vhd](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/blob/master/DE1-SoC/ip/gpio_test/gpio_test.vhd)

```
library ieee;
use ieee.std_logic_1164.all;
use ieee.std_logic_unsigned.all;

entity gpio_test is
	port( clk: 	 	in std_logic;
	      reset: 		in std_logic;
			
	      switches: 	in std_logic_vector(7 downto 0);
	      leds: 		out std_logic_vector(7 downto 0);
			
	      address: 	        in std_logic;
	      write:		in std_logic;
	      writedata: 	in std_logic_vector(7 downto 0);
	      read: 		in std_logic;
              readdata: 	out std_logic_vector(7 downto 0)
	      );
end entity;

architecture rtl of gpio_test is

signal leds_out:		std_logic_vector(7 downto 0);

begin

	-- Output --
	output:
		process(clk, reset)
		begin
			if (reset = '1') then
				leds_out <= x"00";
			elsif (clk'event) and (clk = '1') and (write = '1') and (address = '0') then
				leds_out <= writedata;
			end if;
		end process;
		
	-- Input --
	readdata <= switches when read = '1' and address = '0' else
	(others => '0');
	
	leds <= leds_out;
	
end architecture;
```
* _Open "Tools->Plattform Designer"_
* _Click on "PI Catalog->Project->New Component..." to open the Component Editor_
* _Edit the component "Name" and "Display Name" in the "Component Type" tab_

[[images/EmbeddedLinux/lightweight/componentEditor1.png]]

* _Add your hdl file to Synthesis Files (Files Tab) and press "Analyze Synthesis Files"_

[[images/EmbeddedLinux/lightweight/componentEditor2.png]]

* _Configure the Associated Reset of avalon_slave_0 as reset_

[[images/EmbeddedLinux/lightweight/componentEditor3.png]]

* _Edit signals via "View->Signals"_

[[images/EmbeddedLinux/lightweight/componentEditor4.png]]

* _Connect your component clock/reset/avalon_slave_0 and export conduit_end as "gpio_test_external_connection"_
* _Set the Base address of the avalon_slave_0 to 0x0004_0000 and End address to 0x0004_0001_

[[images/EmbeddedLinux/lightweight/gpio_test.png]]

* _Save your .qsys file and click "Generate HDL"_
* _Add new conduits to the DE1SoC component definition_

[[images/EmbeddedLinux/lightweight/topLevel1.png]]

* _Map the physical connection_

[[images/EmbeddedLinux/lightweight/topLevel2.png]]

* _Start Compilation_
* _Test the Model via "Tools->Programmer"_
* _Click "Auto Detect" select "5CSEMA5" and "OK" then "Yes"_
* _Select "5CSEMA5" and "Change File"_
* _Choose "./output_files/DE1_SoC.sof"_
* _Check "Program/Configure" and click "Start"_

[[images/EmbeddedLinux/lightweight/program.png]]

* _The LEDs between switches and 7-segment display should go off_

* _Generate bsp-editor output_

```
cd ~/intelFPGA/18.1/embedded
./embedded_command_shell.sh 
bsp-editor
```

* _Generate rbf and output_

```
cd ~/intelFPGA/18.1/embedded
./embedded_command_shell.sh 
cd ~/ProjectLocation/output_files
quartus_cpf -c -o bitstream_compression=on DE1-SoC.sof DE1_SoC.rbf
```

* _Generate dts file first by executing embedded_command_shell.sh_

```
sopc2dts --input DE1_SoC.sopcinfo --output DE1_SoC.dts --type dts --board soc_system_board_info.xml --board hps_common_board_info.xml --clocks
```

* _Edit DE1_SoC.dts change "unknown" to "test"_
* _Add line compatible = "test, driver-1.0";_

[[images/EmbeddedLinux/lightweight/dts.png]]

* _Generate dtb from dts_

```
dtc -I dts -O dtb -o DE1_SoC.dtb DE1_SoC.dts
```

* _Copy dts to Buildroot_
* _Build Kernel as usual_

```
cd buildrootLocation/
make
```

* _Create SD-Card image as usual by following this [process](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/wiki/Embedded-Linux-on-DE1-SoC%3A-Testing-your-Embedded-Linux)_
* _Flash SD-Card_

## Console program to access Lightweight Bridge

* _Create custom header "hps_0.h"_

```
cd ~/intelFPGA/18.1/embedded
./embedded_command_shell.sh 

cd ProjectLocation/

PATH=~/intelFPGA_lite/18.1/quartus/sopc_builder/bin:$PATH

sopc-create-header-files DE1_SoC.sopcinfo --single hps_0.h --module hps_0
```

* _Create new Eclipse project and add hps_0.h and hps.h from "<altera>/18.1/embedded/ip/altera/hps/altera_hps/hwlib/include/soc_cv_av/socal"_
* _Add [gpio_test_devmem.h](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/blob/master/driver/gpio_test/src/gpio_test_devmem.h) and [gpio_test_devmem.c](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/blob/master/driver/gpio_test/src/gpio_test_devmem.c) to your project and start compilation_
* _Push the generated binary to the DE1_SoC via SSH_

```
scp fileToCopy usrName@IP_ADDRESS:/home/usrName/
```

* _login via PuttY as root user and copy the binary to the root directory_

```
cd ..
cp home/socfpga/gpio_test .
```

* _execute it by handing over the desired parameters_

```
./gpio_test -h
```

_or_

```
./gpio_test -l 99
```

_or_

```
./gpio_test -s
```

* _with -s you are able to read the Switch status_
* _with -l <uint8_t> you are able to Switch the LED status (each bit stands for a LED)_