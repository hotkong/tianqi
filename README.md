# ☁️ 天气预报


本集成为HomeAssistant的中国用户提供天气实体(`weather`)，支持15天及逐小时预报、各种生活指数，兼容[彩云卡片](https://github.com/fineemb/lovelace-colorfulclouds-weather-card)，无需申请appkey。


> **Fork 说明**
>
> 本仓库 fork 自 [hasscc/tianqi](https://github.com/hasscc/tianqi)，修复了两个问题：
>
> 1. 启动时任一数据接口（常见于 `d1.weather.com.cn/dingzhi`，即预警数据）连接超时，会让整个集成进入 `setup_retry`、所有实体不可用，且只能靠重启恢复；现在首轮刷新失败只记录警告，条目照常加载，coordinator 按自己的周期继续重试。
> 2. HTTP 重试只覆盖 DNS 错误和 5xx，连接超时/连接错误不会重试；现在连接级错误也会做有限重试（2 次，0.5s 起退避），并且首次刷新并发执行，避免单个接口拖慢启动。


> **Note**
> 
> 如果你想使用彩云卡片，请在配置集成时勾选`兼容彩云卡片`。
>
> 由于没有云层覆盖率和24小时后的降水量数据，且彩云卡片需要这些数据，本集成提供的云层覆盖率及降水量(24至48小时)是根据天气状况给的固定数据，仅供参考。


<a name="install"></a>
## 安装/更新

> 以下几种方法任选其一！

#### 方法1: [HACS (**点击这里安装**)](https://my.home-assistant.io/redirect/hacs_repository/?owner=hasscc&repository=tianqi&category=integration)

#### 方法2: 通过 Samba / SFTP 手动安装
> [下载](https://github.com/hasscc/tianqi/archive/main.zip)解压并复制`custom_components/tianqi`文件夹到HA配置目录下的`custom_components`文件夹

#### 方法3: 通过`SSH`或`Terminal & SSH`加载项执行一键安装命令
```shell
wget -O - https://hacs.vip/get | DOMAIN=tianqi bash -
```

#### 方法4: `shell_command`服务
1. 复制代码到HA配置文件 `configuration.yaml`
    ```yaml
    shell_command:
      update_tianqi: |-
        wget -O - https://hacs.vip/get | DOMAIN=tianqi bash -
    ```
2. 重启HA使配置生效
3. 在开发者工具中执行服务 [`service: shell_command.update_tianqi`](https://my.home-assistant.io/redirect/developer_call_service/?service=shell_command.update_tianqi)
4. 再次重启HA使插件生效


<a name="config"></a>
## 配置

> [⚙️ 配置](https://my.home-assistant.io/redirect/config) > 设备与服务 > [🧩 集成](https://my.home-assistant.io/redirect/integrations) > [➕ 添加集成](https://my.home-assistant.io/redirect/config_flow_start?domain=tianqi) > 🔍 搜索 [`天气预报`](https://my.home-assistant.io/redirect/config_flow_start?domain=tianqi)


## 截图
<img width="800" alt="tianqi" src="https://github.com/hasscc/tianqi/assets/4549099/545e5c98-dce3-46b6-95c0-3e42d8a26a9a">

## 相关链接

- 使用教程: https://mp.weixin.qq.com/s/_4aFbsb40qPgII-kYB3phA
- [安装彩云卡片(HACS)](https://my.home-assistant.io/redirect/hacs_repository/?owner=fineemb&repository=lovelace-colorfulclouds-weather-card&category=lovelace)
