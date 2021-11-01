# 快速开始
> 项目针对长安链 v1.2.3版本,如按步骤操作出现问题,请检查是否是版本差异所造成的

鉴于官方wiki并未详细对如何使用docker启动网络进行说明，而此项目中使用了docker进行搭建，那么首先就从网络搭建说起吧。
## 一. 修改长安链相关配置参数
长安链的具体参数，请参照官方文档。
这一步必须在启动网络之前，如网络已经启动但需要修改，请修改后重启网络。
具体配置路径:如下
```bash
${项目根目录}/build/config/${节点编号}
```
值得一提的是: 一旦修改某个参数之后，其他所有的节点必须都要做相应的修改
## 二. docker启动长安链网络
首先进入项目根目录下的docker目录(在这之前确保你已经安装了docker和docker-compose，参考[这里](https://docs.chainmaker.org.cn/tutorial/%E5%BF%AB%E9%80%9F%E5%85%A5%E9%97%A8.html))
```bash
# 根据你所需要的节点数量，启动网络,docker自动会拉取v1.2.3版本的镜像
# 如需使用更新版本，请自己尝试替换
# 四节点网络
git checkout master
bash four-nodes_up.sh
# 16节点网络
git checkout 16peers
bash nodes_up.sh
```
## 三. 配置测试程序的依赖
### 1. test目录下，修改go.mod文件中以下路径为实际目录
clone 修改版的[sdk](https://gitee.com/bluarry/chainmaker-sdk-go)到test文件夹的相对目录"../..",并命名为chainmake-sdk-go.
```
# 将后面"../../chainmaker-sdk-go"替换为实际的相对路径，当然如果你使用的相对路径和我不一样，请修改它
replace chainmaker.org/chainmaker-sdk-go => ../../chainmaker-sdk-go
# 同上
replace chainmaker.org/chainmaker-go/common => ../../chainmaker-sdk-go/common
```
### 2. 拉取其他依赖
```
# 我所使用的golang版本为 go1.16.6
# 在这之前设置GO111MODULE=on
go env -w GO111MODULE=on
# 如果你拉取的比较慢，请设置goproxy
go env -w GOPROXY=https://goproxy.cn,direct
# 升级所有依赖
go get -u
```
## 四.配置长安链sdk相关配置文件
此配置文件为使用sdk必要的配置文件，修改项如下:
```bash
# 确保其中的这些字段路径正确
  user_key_file_path: "../build/config/node1/certs/user/client1/client1.tls.key"
  user_crt_file_path: "../build/config/node1/certs/user/client1/client1.tls.crt"
  user_sign_key_file_path: "../build/config/node1/certs/user/client1/client1.sign.key"
  user_sign_crt_file_path: "../build/config/node1/certs/user/client1/client1.sign.crt"
 # 以及以下路径正确
  trust_root_paths:
        - "../build/config/node1/certs/ca/wx-org1.chainmaker.org"
        - "../build/config/node1/certs/ca/wx-org2.chainmaker.org"
```
*同理，sdk_config1.yml也需要修改*
如目录相对结构没有变化，可不进行修改
## 安装链码，执行测试
### 1. 安装链码
此项目的测试程序，自动会安装链码`rust-asset-management-1.0.0.wasm`
测试程序需要的配置文件路径如下:
```bash
${项目根目录}/test/sdkop/ConstConfig.go
```
请按照实际测试需求进行修改,如无特殊需求，可不进行修改
### 2.执行测试
如果一切顺利的话，此时你执行以下代码将执行成功，并且有显示具体的TPS数值。
```bash
go run main.go
```

