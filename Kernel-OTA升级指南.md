1. 将`upgrade_kernel_tools_0604.tar.gz` 文件解压到windows电脑盘,任意盘都可以.
2. 将机器平板和 windows电脑保持同一个局域网,机器平板端输入7636
3. 进入解压之后的`upgrade_kernel_tools` 目录, 打开windows 下的PowerShell终端, 将`run_rk3588_linux_ota_single.bat` 文件拖到终端,按Enter键开始执行,提示输入
平板的ip, 比如192.168.77.219

4. 接下来就是等待Kernel升级.整个执行过程如图:

<img width="900" height="600" alt="ca32db949ea493fff0f664ea8aa84ed5" src="https://github.com/user-attachments/assets/938bf618-7083-402b-8948-289f2b8377a7" />

5. 重启机器,重新在机器平板输入7636,打开windows 下的PowerShell终端, 将`check_rk3588_linux_ota_remote.bat` 文件拖到终端,按Enter键开始执行,提示输入
平板的ip, 比如192.168.77.219. 等待脚本执行,如果升级成功会输出 `OTA upgrade success.`, 失败会输出 `OTA upgrade failed.`