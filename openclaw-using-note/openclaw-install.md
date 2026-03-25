# Openclaw 安装指南

—— macos上安装openclaw

## 硬件信息和软件版本

8G内存，macos 13，算是最低配置了。

![](./assets/images/clipboard-1774277168255-gnnb-1774277168271-0qan-1774277543416-qnps.png)

## github加速

使用switchhosts，自动更新host文件中github站点的相关ip地址。

switchhost下载链接：[https\://github.com/oldj/SwitchHosts/releases](https://github.com/oldj/SwitchHosts/releases)

一个可用的定时更新的github站点列表：[https\://gitlab.com/ineo6/hosts/-/raw/master/hosts](https://gitlab.com/ineo6/hosts/-/raw/master/hosts)

配置好switchhosts之后，下载github仓库就比较快了。

下图为一个配置好的例子，最下方显示了更新时间。

![](./assets/images/clipboard-1774278155770-zqv2-1774278155778-pqdq.png)

## 使用npm安装

国内直接用homebrew安装不方便，所以分步骤进行，先安装nvm，再使用nvm安装nodejs，然后再安装openclaw。

0. 安装开发工具

```
xcode-select --install
```

1. 先安装nvm

```
curl -o- [https\://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh](https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh) | bash
```

刷新配置文件

```
source ~/.zshrc
```

或者

```
source ~/.bashrc
```

安装好nvm之后，检查下面命令的输出，如果为空，说明安装失败。

```
nvm ls-remote
```

nvm安装完成后，会输出一些内容，大意是把下面的部分写到配置文件中去，否则下次再打开电脑，可能就发现nvm找不到了。

```
export NVM_DIR="$HOME/.nvm" [ -s "$NVM_DIR/nvm.sh" ] && . "$NVM_DIR/nvm.sh" # This loads nvm [ -s "$NVM_DIR/bash_completion" ] && . "$NVM_DIR/bash_completion" # This loads nvm bash_completion
```

2. 再安装node.js >= 20

如果上一步的执行结果不为空，则继续执行

```
# 安装22版本的node
nvm install 22
```

安装成功后执行 `node -v`，确认输出结果类似下面的，才算是安装成功。

![](./assets/images/__2026-03-23_23_26_03-1774279642493-c4nr-1774279642523-8zsz.png)

3. 安装openclaw

`npm install -g openclaw`

安装结束后，执行`openclaw onboard --install-daemon`开始第一次运行小龙虾，这时你会面对一堆设置，**请至少把最开始的安全声明读完**。openclaw的安全问题最近非常热，很多人因为配置时候的疏忽信用卡被盗刷。

> 比较推荐的方案是，用一台抹掉所有个人隐私信息的电脑来运行它，并且在不确定的情况下，不要把你的小龙虾暴露到公网IP上去，也不要用任何机器人来连接它。

等到你对这些操作的细节和背后的安全机制有足够了解之后，再做进一步的探索。

执行完第一次运行的命令之后，执行下面的命令，就能看到当前的运行状态了。

![](./assets/images/clipboard-1774280500882-r8k7-1774280500892-z3qb.png)

怎么关掉它呢？`openclaw gateway stop`。

最常用的命令

```
openclaw gateway stop   # 关闭
openclaw gateway start  # 启动
openclaw gateway status # 查看状态
```

