Welcome to the box wiki!
背景
本项目诞生之初是为了管理嵌入式linux中三大件的编译，即uboot、kernel、rootfs。在熟悉编译流程之后，Box编译框架也可支持应用层中大型c++项目的编译。

使用
make app 编译多所有的应用层文件 
make bsp 编译板级支持包 （uboot、kernel、rootfs）
make XXX 单独编译某一个模块，支持编译单个应用程序，或者是单个bsp包

生成物：
编译完成后，生成物在 ./output
./output/app 存放app相关的编译生成物
./output/bsp 存放bsp相关的编译生成物