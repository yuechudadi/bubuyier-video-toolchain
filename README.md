# 布布一二视频生成工具链清单

记录再生成一段《我不饿》同类布布一二直生成视频时调用的全部东西。
本仓库只存清单与链接，不含黄小B IP 原图/GIF（版权归原作者，不分发）。

## 一、生成模型（无公开下载）

- Muse Video 2：经 Muse 视频生成工具调用，单条最长 30 秒、同步声音、参考图锁角色、可续写。无公开权重、无下载地址。
- Muse Image 2：生图/设定图，同样无公开下载。
- LoRA 权重不参与此路线（V8 只学表情包特写，做不了双人场景，已实测）。

## 二、本地技能（自有库，云机路径）

- `~/workspace/custom-skills/bubuyier_pre_delivery_gate/SKILL.md` 开工与交付验收总闸
- `~/workspace/custom-skills/reference_character_video/SKILL.md` 参考图锁角色视频
- `~/workspace/custom-skills/bubuyier-comics/SKILL.md` 漫画/角色规范
- `~/workspace/custom-skills/character-refs/SKILL.md` 角色参考管理

## 三、本地角色依据（自有库，云机路径）

- 第一准则：`~/workspace/bubu-dudu/布布一二-768精选训练图集-第一准则.md`
- 图集：`~/workspace/bubu-dudu/training-2026-12-11-curated/`（768 组原图+同名 txt，索引 index_768.tsv；空间扩充至 1127 组）
- 《我不饿》参考图：pic1_0653、pic3_0014 及设定图，见 `~/workspace/video-projects/13040ca4-f56a-5bc4-8c11-3c27793f453c/refs/`
- 嘴形参考：`~/workspace/bubu-dudu/mouth-refs/` + `MOUTH_GUIDE.md`
- 异常图黑名单：动作库 `blacklist.tsv`
- 提示词库：`~/workspace/muse-video-prompts`（205 条）

## 四、公开下载链接（单独罗列）

| 工具 | 用途 | 下载链接 |
|---|---|---|
| ffmpeg 9.1 | 逐秒抽帧、裁脸放大验收、转码 | https://ffmpeg.org/download.html |
| Python 3 | 拼图联系表、裁切脚本 | https://www.python.org/downloads/ |
| Pillow | Python 图像处理库 | https://pypi.org/project/pillow/ |
| Git | 版本管理 | https://git-scm.com/downloads |
| VS Code | 看代码/改脚本 | https://code.visualstudio.com/download |

## 五、验收清单（生成后逐帧）

布布为一二 1.1 倍；小 w 嘴在腮红线、不在两眼间；无鼻子；眼睛默认睁开；
每只手数 ≤2；背面/侧面圆球尾巴；一二细黑领带+小黑蝴蝶结都在；
躲道具后身体不扭曲；拿起道具原位不复制；杯口对嘴；光源画出来；
画面铺满无空色带；结尾不默认抱抱；音色/口型未核验时明说。
生成前须经用户同意，一次同意只限一次尝试。
