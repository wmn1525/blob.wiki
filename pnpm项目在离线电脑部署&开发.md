在联网的电脑开发pnpm项目，开发完成后，将项目移植到离线的电脑，需要支持项目本地编译和启动。
核心就是将pnpm的依赖包同步到离线的电脑。

***

操作指南

* 1.将项目的pnpm store打包，pnpm下载的依赖包都在一个文件目录（ 通常为磁盘根目录./pnpm-store）下。
命令： `pnpm store path` 查看store目录

* 2.拷贝步骤1的store压缩包到离线的机器上，解压到指定的目录：custom_store_path/xxxx

* 3.设置pnpm的store路径为步骤2中的解压目录
命令： `pnpm config set store_dir /path/to/.pnpm-store`

* 4.到项目目录下，执行离线安装依赖
命令： `pnpm install --offline`
