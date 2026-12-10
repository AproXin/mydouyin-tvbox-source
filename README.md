# mydouyin-tvbox-source

个人自用的 TVBox 直连采集站订阅，供 **MyDouyin TV（影视 / MyTV 模式）** 使用。

## 用法

在 MyDouyin「影视 → 片源 → 添加 TVBox 订阅」里填入：

```
https://ghproxy.net/https://raw.githubusercontent.com/AproXin/mydouyin-tvbox-source/main/api.json
```

镜像不可用时改用直连：

```
https://raw.githubusercontent.com/AproXin/mydouyin-tvbox-source/main/api.json
```

## 说明

- 只收录 `type: 1`（直连 CMS 采集接口）站点，不需要 Java/JS 源引擎，电视版可直接跑。
- 站点可用性随采集站自身状态变化，失效属正常，可自行替换 `api.json` 中 `api` 字段。
- 本仓库不托管任何视频内容，仅保存接口地址；内容来源与合法性由各采集站及使用者自行负责。
