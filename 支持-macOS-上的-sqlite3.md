### 环境
安装 [vscode](https://code.visualstudio.com/) 和 [Node.js](https://nodejs.org/en/)

### 打包
``` bash
git clone git@github.com:ppz-pro/ppz.vscode.git # 克隆代码仓库
cd ppz.vscode # 进入项目文件夹
npm install # 安装项目依赖
npm install -g vsce # 安装打包工具
vsce package # 开始打包
```

> 由于“网络原因”，安装依赖可能会比较慢  
> 安装 sqlite3 的驱动时，很容易失败（就算换了国内的源也不行），可以多试几次，或连手机热点安装

最终会在项目根目录生成一个 ```ppz-0.3.2.vsix``` 的安装包  

### 安装
![使用安装包安装皮皮仔](https://s1.328888.xyz/2022/08/01/Fe5YK.png)