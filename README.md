# Eclipse-VSCODE
1.这个仓库主要用于介绍如何将eclipse工程移植到vscode平台中，目前已验证编译可运行，风险尚未明确
本次搭建环境为STM32F27芯片(Pin对Pin GD32F450VI芯片)，代码为PT72中Bootloader部分
注意：eide.yml路径需要根据自己文件路径重新配置，提供的配置为例程绝对路径
1.VSCODE下载插件

2.下载后重启，点击EIDE

3.点击设置工具链
前提是电脑已安装好IAR Workbench，显示✔代表已设置并且可用

4.设置iccarm路径
这里路径只需要设置到arm目录即可，bin/目录下有iaccarm.exe等编译工具

5.直接导入Eclipse工程
6.文件配置
1)排除不使用的文件(关键)
如何设置：选择EIDE->项目资源->找到报错的文件如stm32f4xx_fsmc.c->点红色图标进行排除
原因：使用的是STM32F427的芯片，不需要支持FSMC的功能(按需设置)

2)添加启动文件(关键)
如何设置：在VSCODE中选择EIDE->项目资源->右键添加文件->选择文件类型为any->选择startup_stm32f427xx.s
原因：启动文件不匹配时，VSCODE会使用自带的启动文件，这会直接导致估计启动异常，芯片复位后找不到正确的复位地址，直接死机。
并且编译大小与Eclipse大小不一致，正常的bootloader大小基本编译后是大小相同的。

7.选择芯片包
首次添加时建议选择下载
(这里选择STM32F4系列-烧录时选择为GD32F45OVI)

8.构建器配置
1)切换编译工具链到IAR_ARM(前提是在前面3.中已正确配置IAR工具链目录，显示✔代表可用)


2)其他构建配置(内核/浮点数/icf文件)
CPU: Cortex-M4
浮点数选项: single
链接接脚本路径：stm32f4xx_flash.icf
注意链接脚本是Eclipse工程根目录下的文件，用于设定起始地址，大小等配置

9.添加库路径以及预处理宏定义
注意：需要设备本身安装有IAR才行，这里都是设置IAR加STM32F4标准库的路径以及文件内部的目录结构
宏定义注意事项：APP代码需要定义宏"_CS_APP"，这个是Bootloader不需要定义。

10.设置烧录器路径


11.设置烧录配置
如何设置：eide.yml中找到JLink配置，修改cpuName为指定芯片，保持即可
选择烧录方式SWD,芯片类型输入全称，如果设置为null，则每次在vscode中烧录时都需要手动选择芯片

设置无效时需要手动选择芯片，如果已设置请忽略


12.项目配置(按需修改)
用于修改生成的hex文件名称，以及Debug输出路径，如图配置hex文件路径为./build/Debug/xx.hex

完整eide.yml配置表
version: "4.1"
name: DriveControllerBoot-PT72-COD
type: ARM
deviceName: STM32F427VITx
packDir: .pack/Keil/STM32F4xx_DFP.2.14.0
srcDirs:
  - eCek
  - FreeRTOS
  - settings
  - Src
  - ../../../IAR/STM32F4_DSP_StdPeriph/STM32F4xx_StdPeriph_Driver/src
virtualFolder:
  name: <virtual_root>
  files:
    - path: startup_stm32f427x.s
  folders: []
dependenceList: []
outDir: build
miscInfo:
  uid: ea4eb3e2e8c71b7117cb07aaa02b36fd
targets:
  Debug:
    cppPreprocessAttrs:
      defineList:
        - USE_STDPERIPH_DRIVER=1
        - STM32F427_437xx=1
        - _CS_DEBUG
        - _CS_TRACE_LEVEL=7
        - bool=char
        - STM32F427xx
      incList:
        - .
        - ../../../IAR/STM32F4_DSP_StdPeriph/CMSIS/Include
        - ../../../IAR/STM32F4_DSP_StdPeriph/CMSIS/STM32F4xx/Include
        - ../../../IAR/STM32F4_DSP_StdPeriph/STM32F4xx_StdPeriph_Driver/inc
        - c:/Program Files (x86)/IAR Systems/Embedded Workbench 8.1/arm/inc
        - c:/Program Files (x86)/IAR Systems/Embedded Workbench 8.1/arm/inc/c
        - FreeRTOS/include
        - FreeRTOS/portable/IAR/ARM_CM4F
        - Src
        - eCek
        - Src/CmdLine
        - Src/DncpStack
        - Src/DeviceUpdate
        - Src/Driver
        - Src/Manufacture
        - Src/LuipApi
      libList: []
    excludeList:
      - ../../../IAR/STM32F4_DSP_StdPeriph/STM32F4xx_StdPeriph_Driver/src/stm32f4xx_fsmc.c
    settings: {}
    toolchain: IAR_ARM
    toolchainConfigMap:
      GCC:
        archExtensions: ""
        cpuType: Cortex-M4
        floatingPointHardware: none
        options:
          version: 5
          afterBuildTasks: []
          asm-compiler:
            ASM_FLAGS: ""
          beforeBuildTasks: []
          c/cpp-compiler:
            CXX_FLAGS: ""
            C_FLAGS: ""
            language-c: c11
            language-cpp: c++11
            one-elf-section-per-data: true
            one-elf-section-per-function: true
            optimization: level-debug
            warnings: all-warnings
          global:
            $float-abi-type: hard
            misc-control: []
            not-use-syscalls: true
            output-debug-info: enable
            use-newlib-nano: true
          linker:
            $outputTaskExcludes:
              - .bin
            LD_FLAGS: ""
            LIB_FLAGS: ""
            output-format: elf
            remove-unused-input-sections: true
        scatterFilePath: ""
        storageLayout:
          RAM: []
          ROM: []
        useCustomScatterFile: true
      IAR_ARM:
        archExtensions: ""
        cpuType: Cortex-M4
        floatingPointHardware: single
        options:
          version: 1
          afterBuildTasks: []
          asm-compiler:
            case-sensitive-user-symbols: true
          beforeBuildTasks: []
          c/cpp-compiler:
            destroy-cpp-static-object: true
            optimization: no
          global:
            endian-mode: little
            output-debug-info: enable
            printf-formatter: auto
            runtime-lib: normal
            scanf-formatter: auto
          linker:
            $outputTaskExcludes:
              - .bin
            auto-search-runtime-lib: true
            config-defines: []
            output-format: elf
            perform-cpp-virtual-func-elimination: enable
        scatterFilePath: stm32f4xx_flash.icf
        storageLayout:
          RAM: []
          ROM: []
        useCustomScatterFile: true
    uploadConfigMap:
      JLink:
        baseAddr: ""
        bin: ""
        cpuInfo:
          cpuName: "GD32F450VI"
          vendor: "null"
        otherCmds: ""
        proType: 1
        speed: 8000
    uploader: JLink
  Release:
    cppPreprocessAttrs:
      defineList: []
      incList: []
      libList: []
    excludeList: []
    settings: {}
    toolchain: GCC
    toolchainConfigMap:
      GCC:
        archExtensions: ""
        cpuType: Cortex-M3
        floatingPointHardware: none
        options:
          version: 5
          afterBuildTasks: []
          asm-compiler:
            ASM_FLAGS: ""
          beforeBuildTasks: []
          c/cpp-compiler:
            CXX_FLAGS: ""
            C_FLAGS: ""
            language-c: c11
            language-cpp: c++11
            one-elf-section-per-data: true
            one-elf-section-per-function: true
            optimization: level-debug
            warnings: all-warnings
          global:
            $float-abi-type: hard
            misc-control: []
            not-use-syscalls: true
            output-debug-info: enable
            use-newlib-nano: true
          linker:
            $outputTaskExcludes:
              - .bin
            LD_FLAGS: ""
            LIB_FLAGS: ""
            output-format: elf
            remove-unused-input-sections: true
        scatterFilePath: ""
        storageLayout:
          RAM: []
          ROM: []
        useCustomScatterFile: true
    uploadConfigMap:
      JLink:
        baseAddr: ""
        bin: ""
        cpuInfo:
          cpuName: "null"
          vendor: "null"
        otherCmds: ""
        proType: 1
        speed: 8000
    uploader: JLink

