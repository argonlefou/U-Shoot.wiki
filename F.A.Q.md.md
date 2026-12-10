
### Q: How to get a U-Shoot debug file ?
- Run U-Shoot by a command line by adding the `-v` option. (example : `U-Shoot.exe -game=hod2pc -v`)
- The log file will be present in U-Shoot main folder, the filename will be something like `Debug_2026-05-13_21-27-17.txt`

***

### Q: U-Shoot can't start a game without gaining administrator privilege
There are a couple of known cases where U-Shoot **_MUST_** have admin privilege to start a game :
- If the target game exe is located in a system folder, it may be required for any program to have administrator privilege to execute/read/write into this directory.
- If the target game exe has any compatibility option set in Windows (Right-Click -> Properties -> Compatibility). By design, the OS will need administrator privilege to start the process.

***

### Q : Where does U-Shoot save my settings ?
- General program settings as well as default Inputs and Path are saved into U-Shoot main folder in `/UserData/Config.xml`.
- Each specific game option and inputs are saved into the corresponding `.xml` file into U-Shoot `/UserData/Games/` folder.

*** 

### Q : DemulShooter had Model2 support, why was it removed ?
The old Model2 emulator is, well.... old. Too old.  
Better options are now available to play Model2 games :
- [MAME](https://www.mamedev.org/) can now perfectly emulate that system and offers Raw Input and Output capabilities
- [SM2-EMU](https://github.com/dmanlfc/sm2-emu) is an even more recent emulator with also Raw Input and Outputs capabilities

*** 

### Q : DemulShooter had Chihiro support, why was it removed ?
Same reason as above :
- [XEMU](https://github.com/Tovarichtch/xemu) now has a fork to run Chihiro games much better than the ols cxbx-reloaded emulator  
<br>
Also, there are 2 Decomp versions of Chihiro game worth trying (running fine with a lot of input/outputs features) : 
- [The House of the Dead III](https://github.com/Kerubu/hotd3-recomp)  
- [Virtua Cop 3](https://github.com/KG2G/vcop3-recomp)  

*** 

### Q : And what about missing Raw Thrills games  ?
They will be added in U-Shoot when (if ?) LinuxLoader team add support for them to their emulator.  
In the meantime, [TeknoParrot](https://teknoparrot.com/fr/) is the only working solution (along with [DemulShooter](https://github.com/argonlefou/DemulShooter) if needed).  
Those games are :
- Aliens Armageddon
- Jurassic Park
- Target Terror GOLD
- Terminator Salvation