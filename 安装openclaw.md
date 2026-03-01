## 01 需要的软件

### 1 安装node
https://nodejs.org/en/download
版本  v24.14.0   LTS 是指长期支持的版本，下载这个个会好一点

![1772382363361](C:\Users\admin\AppData\Roaming\Typora\typora-user-images\1772382363361.png)

我们现在已经有了可以安装大龙虾的电脑配置了

### 2 使用node 安装openclaw

 我们借助AI 去辅助我们，元宝的deepseek 大厂，因此deepseek是解决官方deepseek的深度思考的AI版本
手动安装：
如果你已经安装了 Node.js（版本需 ≥ 22），可以直接通过 npm 安装

![1772382496294](C:\Users\admin\AppData\Roaming\Typora\typora-user-images\1772382496294.png)



![](D:\openclaw\使用cmd安装.gif)

```
npm install -g openclaw@latest
```

#### **2.1 需要安装git 这个软件**

遇到问题问AI

![1772382816636](C:\Users\admin\AppData\Roaming\Typora\typora-user-images\1772382816636.png)


下载地址：https://git-scm.com/install/windows

```
这个有点慢，我开下魔法，后面传到网盘上 蓝奏云网盘
https://wwbsp.lanzoum.com/iivB63jjlt6d
密码:1x0h
```

#### 2..2 每次安装一个软件需要重新打开cmd  

也就是需要把刚安装的git这个软件的指令加载进来

![1772382945680](C:\Users\admin\AppData\Roaming\Typora\typora-user-images\1772382945680.png)

#### 2.3 打开命令行工具 

随便一个文件夹路径 输入 cmd  回车 就打开了

#### 2.4 安装大龙虾openclaw的代码

    看到这样说明，我们接近成功了【这个提示我们这个大龙虾的代码一斤开始下载了，提示我们有些大龙虾这个软件以来的文件可能国企了，或者版本太老太旧之类的，这个不影响】
    ```
    D:\openclaw>npm install -g openclaw@latest
    npm warn deprecated inflight@1.0.6: This module is not supported, and leaks memory. Do not use it. Check out lru-cache if you want a good and tested way to coalesce async requests by a key value, which is much more comprehensive and powerful.
    ```
    added 683 packages in 3m
    
    126 packages are looking for funding
      run `npm fund` for details

**提示我们已经安装代码成功了**

### 3 配置大龙虾的参数

![1772383766218](C:\Users\admin\AppData\Roaming\Typora\typora-user-images\1772383766218.png)

#### 3.1 配置使用的AI  

这里我使用的minimax,因为很便捷

在cmd 里面使用【openclaw onboard】 这个指令是区配置参数的，关系使用的AI服务来自哪一家的就行

清理了下内存这个目前已经消耗C盘2G


我们重新开始，刚才忘记录制了

我们开始勾选配置

5.1.1 这个时候我们注册一个minimax  作为大龙虾的AI处理信息和决策的的AI工具支持
注册后我们点击授权就好了。----->没有使用apikey,每次启动{openclaw onboard}我们需要手动授权

如果你没有在浏览器登录或者注册，顺手注册一个，
   停止刚才的cmd运行的代码就行  
   鼠标点击 那个黑盒子对话框:
   然后按住ctr+D
我们已经完成AI配置授权了

#### 3.2 我们配置飞书，作为和大龙虾沟通的方式
##### 3.3.1 自行安装失败，我们就手动安装
    o  Select channel (QuickStart)
    |  Feishu/Lark (飞书)
    |
    o  Install Feishu plugin?
    |  Download from npm (@openclaw/feishu)
    Downloading @openclaw/feishu…
    Error: spawn EINVAL

##### 3.3.2 手动安装方式
npm install -g @openclaw/feishu

```安装成功的样子
    D:\openclaw>npm install -g @openclaw/feishu
    
    added 52 packages in 14s
    
    14 packages are looking for funding
      run `npm fund` for details
    
    D:\openclaw>再次配置，不过这个勾选跳过openclaw 下载飞书插件
5.2.4 其他配置
比如我选了sikll勾选安装，
勾选了githubapi  目前不知道干啥的，反正不影响运行【大概是区读取gihub上的开源仓库的代码】
其他的api 比如
o  Set GOOGLE_PLACES_API_KEY for goplaces?
|  No
|
o  Set GEMINI_API_KEY for nano-banana-pro?
|  No
|
o  Set NOTION_API_KEY for notion?
|  No
|
o  Set OPENAI_API_KEY for openai-image-gen?
|  No
|
o  Set OPENAI_API_KEY for openai-whisper-api?
|  No↑↓
|
这些api 都勾选否，需要的时候再去配置
```

#### 3.3 其他配置参数

 hook 是指和大龙虾对话的时候，使用什么方式区记录对话内容。
我勾选了session 这个方式
↑↓键盘区移动选项，空格键点击后选择：选中，再回车确认

弹出来这个新的cmd 黑盒子对话，是大龙虾运行的后台，不用管，缩小后放在后台不要关闭就行
我们看到已经打开了一个浏览器界面，表面我们已经可以让大龙虾干活了。
我们勾选 webui  在网页和机器人对话

<video src="D:\openclaw\配置参数openclaw.mp4"></video>

## 4 运行一个案例：
1 先关闭运行的openclaw
   停止刚才的cmd运行的代码就行  
     1 鼠标点击 那个黑盒子对话框:
     2 然后按住ctr+D
2 重新启动
【1 我设置默认浏览器但是edge ，因为大龙虾他操作的是chrome ，所以我修改了默认流浏览器】
【2  chrome的搜索引擎要改成dege  不然没有梯子无法使用Google浏览器搜索东西】
openclaw onboard

1 配置的时候因为之前已经有配置过了使用默认的就行
*  Config handling
|  > Use existing values

2 配置和大龙虾的对话方式
*  How do you want to hatch your bot?
|    Hatch in TUI (recommended)
|  > Open the Web UI

哦哦，这个skill 选择是是说从哪里下载skill文件 我选了github 网站和openclawhub这个网络的来源
这个大龙虾还是使用了默认的google引擎，但是没有魔法使用不了，下次提示词嫁给他，不过我发现
他会自己去找其他办法获取信息，即使浏览用不了
https://www.google.com/search?q=OpenClaw+ecommerce+automation+shopping+case

我们运行一个案例看看
![1772384072154](C:\Users\admin\AppData\Roaming\Typora\typora-user-images\1772384072154.png)





## 遇到的问题

### 安装飞书失败

    o  Select channel (QuickStart)
    |  Feishu/Lark (飞书)
    |
    o  Install Feishu plugin?
    |  Download from npm (@openclaw/feishu)
    Downloading @openclaw/feishu…
    Error: spawn EINVAL

问AI：打开联网，因为这个deepseekR1是没有如何安装大龙虾的记忆的
npm install -g @openclaw/feishu

## 安装遇到问题
D:\openclaw>node -v
v24.14.0

D:\openclaw>npm install -g openclaw@latest
npm error code ENOENT
npm error syscall spawn git
npm error path git
npm error errno -4058
npm error enoent An unknown git error occurred
npm error enoent This is related to npm not being able to find a file.
npm error enoent
npm notice
npm notice New minor version of npm available! 11.9.0 -> 11.11.0
npm notice Changelog: https://github.com/npm/cli/releases/tag/v11.11.0
npm notice To update run: npm install -g npm@11.11.0
npm notice
npm error A complete log of this run can be found in: C:\Users\admin\AppData\Local\npm-cache\_logs\2026-03-01T13_09_01_393Z-debug-0.log


这个提示我我们需要安装git 这个软件{这个是用来管理文件的版本的，记录每一版本文件的差异的工具}

