> 如果你的手机原生支持 eSIM，也可以通过 Giffgaff App 进行操作。

以下是转换的步骤：

### 下载 Postman 软件
前往 [Postman 官网下载](https://www.postman.com/downloads/) 适合你操作系统的安装包，并按照指示安装。

### 导入配置
访问 [postman 脚本页](https://github.com/360card/giffgaff) 下载配置脚本并导入到 Postman。

依次点击：“Menu” - “File” - “Import” ，选择刚下载的脚本文件进行导入。

### 获取授权 Access Token
通过保存的脚本向服务器发起请求，获取 Access Token 来验证用户身份。登录并授权后，将返回 Token。
左侧选择 Giffgaff-xxxx 这个新导入的 Collection，在右侧页面选择 Authorization 这个页签，把页面拉到最下面后点击 Get New Access Token 按钮。
这时页面会弹出 Giffgaff 登录页。根据提示输入登录信息，验证成功后点击 process，Token信息会被配置到 Collection 中，后续就能使用它。

> 以下操作都是直接点击 Send 发送请求。
### 发送认证邮件
发送认证邮件到你的邮箱。

### 二次验证 - 邮箱
在 body 位置 json 的 code 节点下输入收到的邮箱验证码点击 Send 完成二次验证。

### 获取会员资讯
执行获取会员信息的请求，确认用户相关信息是否正确。

### 生成新的 eSIM 空卡
请求预留 SIM 卡编号，相当于新开一张空白 SIM 卡。

### 发起换卡
发起换卡请求，关闭旧的实体卡，启动新的 eSIM。

### 生成 eSIM 配置文件
请求以生成 eSIM 配置文件。

### 获取 eSIM 下载地址
获取的下载地址可用于在相应平台激活 eSIM。

### 生成二维码（可选）
将下载地址转换成二维码，方便直接扫描激活。