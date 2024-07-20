Welcome to the Universal Brushed Motor Controller based on NRF52840 - Firmware wiki!

Board supports position and speed control for various brushed motors. Tested on both, Pololu and DFrobot motors!

# Building for specific motor
By default, KConfigs are written for [Pololu 2828](https://www.pololu.com/product/2828) motor. To change that, TODO!!!

# Communication with the device
## Bluetooth
TODO
## Serial Shell
1. Connect board via USB cable
2. identify COM port
3. Connect using console/[puTTY](https://putty.org/)/[GUI Hostapp](https://github.com/eSqadron/NRF52840-Brushed-Motor-Controller-HostApp/tree/main)/Python API
4. In case of console or puTTY - type help for list of commands

# Supported functionalities (and commands)
<table><thead><tr><th>shell command</th><th>BT</th><th>BT</th><th>Description</th></tr></thead><tbody><tr><td>channel</td><td></td><td></td><td>get currently activated channel</td></tr><tr><td>channel &lt;val&gt;</td><td></td><td></td><td>Set channel to &lt;val&gt; (counting from 0)</td></tr><tr><td>drv_version</td><td></td><td></td><td>Get driver version</td></tr><tr><td colspan="4">Mode Control</td></tr><tr><td>mode pos</td><td></td><td></td><td></td></tr><tr><td>mode speed</td><td></td><td></td><td></td></tr><tr><td colspan="4">Motor On/Off Control</td></tr><tr><td>motor start fwd</td><td></td><td></td><td></td></tr><tr><td>motor start bck</td><td></td><td></td><td></td></tr><tr><td>motor stop</td><td></td><td></td><td></td></tr><tr><td colspan="4">Motor direct speed/position cotnrol</td></tr><tr><td>speed</td><td></td><td></td><td>Get current speed</td></tr><tr><td>speed &lt;val&gt;</td><td></td><td></td><td>Set speed to &lt;val&gt;</td></tr><tr><td>pos</td><td></td><td></td><td></td></tr>
<tr><td>pos &lt;val&gt;</td><td></td><td></td><td></td></tr><tr><td>pos zero</td><td></td><td></td><td>Set current position as zero</td></tr><tr><td>actual_direction</td><td></td><td></td><td></td></tr><tr><td colspan="4">Template control - TODO</td></tr></tbody></table>

