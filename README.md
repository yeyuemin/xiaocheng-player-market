<p align="center"><img src="icon.png" width="128"></p>

# 小橙播放器插件市场
catalog: market/catalog.json（schemaVersion 1）
插件 .koreplugin 放 GitHub Release，catalog 的 url 填 Release 下载直链，size/sha256 用 tools/gen_catalog.py 生成。
仅收录本地源码构建并用小橙固定签名重签的插件；外部 VPM 模块按其发布者签名原样托管需确认授权。
kind=vpm 条目引用 JLPlay 市场（hjdhnx/JLPlay-market）目录的 VPM 模块直链，模块自带签名、安装走 VPM 验签与信任确认，不绑定小橙本体签名；2027-01-01 补入 21 条。
演员库 VPM 条目（com.fanren.actress）引用 fanren 第二源（hoyittvggfh45/fanren-apk-plugins koreplay/catalog.json）直链，2027-01-01 补入；其最新版标注须宿主 2027.01.04。
2027-01-02 同步上游 b46：新增离线下载 download 1.0.46，ui 1.0.64，java/media3/python/quickjs/node/nodeprojects 1.0.46（Release v2）；catalog 共 38 条（源码插件 16 + VPM 22）。
