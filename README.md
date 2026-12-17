# muse-b-guide-26
Muse 常用工具索引与常见问题文档
# Muse Skill 实测清单与常用索引

个人实测记录，非官方文档。主要整理 Muse 常用 Skill 的分级取舍、装前审计清单与相关工具索引，清单会随实测结果持续更新。

> 完整内容采用「只留刚需、先审后装」原则，不推荐无脑堆叠依赖，也不建议将账号密码填入任何第三方页面。

## 在线汇总入口（外部清单）

由于第三方入口链接和奖励规则会不定期变动或失效，相关外部导航统一托管在独立页面维护：

- **Muse B List（持续更新）**：[点击查看外部汇总页](https://telegra.ph/Muse-B-List-12-17)
- **环境说明**：页面及对应入口需在可正常访问境外网络且已安装 Telegram 客户端的环境下打开。
- **使用提醒**：请以 Muse 官方邀请页的实时规则和额度为准；页面内记录的数字多为历史测试值，额度规则调整后通常不再准确，切勿购买邀请码或成品号，也不要在陌生机器人里输入登录验证码或密码。

---

## 一、已装，正在用

*安装前均做过基础静态审计：确认是否联网、会写哪些文件、是否需要账号或付费。*

| Skill | 说明与使用定位 | GitHub 搜索词 | 仓库标识 |
| :--- | :--- | :--- | :--- |
| **主动学习 active-learning** | 卡住时不硬撑：先分类是信息缺口还是技能缺口，再去查、去学、最小测试验证，成功的方法记台账复用（思路源自 HoneyBiu《让Muse 学会主动性学习》） | `muse-active-learning` | `shuo4476-ship-it/muse-active-learning` |
| **UI/UX Pro Max** | 做页面/小工具时提供配色、字体、风格候选与 UX 检查单；本地数据，不联网；已有设计规范的项目以自己规范为准，只当候选库 | `ui-ux-pro-max-skill` | `nextlevelbuilder/ui-ux-pro-max-skill` |
| **Muse Video Prompt** | Muse 内置视频提示词工作流：六段式模板拆段生成、拼接、抽帧验证，适合做 AI 短视频参考 | `muse-video-prompt-skill` | `masonmosen/muse-video-prompt-skill` |
| **读 X 帖子 x_post_fetch** | 把 X 链接丢给 Muse，读取全文、串文和回复，免去手动截图转述（仅安装读 X 这一组） | `muse-tan` | `nyanshiba/muse-tan` |
| **动效设计 motion-design** | 网页动效原则与实现参考，做交互页面时按需调用 | `motion-design-skill` | `LottieFiles/motion-design-skill` |

## 二、只借方法，不装本体

*方法本身好用，但整包安装的维护成本不划算。*

| 项目 | 取舍说明 | GitHub 搜索词 | 参考仓库 |
| :--- | :--- | :--- | :--- |
| **小说写作与审稿（自制）** | 覆盖写章、审稿、人物卡与去 AI 味八维检查；仅摘取检查脚本思路及「先修叙事架构、再修文笔」的方法，不整包安装 | `oh-story-claudecode / sepia` | `zenstory-ai/oh-story-claudecode`、`Nanako0129/sepia` |
| **女娲 Nuwa** | 把个人方法蒸馏成 skill 的 meta-skill；仅借四招（先验快照、封存考题、三重验证、诚实边界）并入主动学习 | `nuwa-skill` | `alchaincyf/nuwa-skill` |
| **Concat（视频剪辑）** | 开源剪辑器，支持多轨、自动字幕与抠像；目前仍为 beta 且体积不小，视频没量产前暂不安装 | `Concat` | `jub0t/Concat` |

**为什么只借方法？**
整包安装等于多养一个需要跟版本、查权限、修冲突的依赖；把核心方法并入自己现有流程，维护成本更低且效果一样可验证。判断标准很简单：**这个 skill 停更半年，我的流程会不会跟着停？会，就只借方法。**

## 三、评估过，没装

*不是项目不好，而是与现有能力重叠或使用门槛不划算。*

| 项目 | 未安装原因 | GitHub 搜索词 | 参考地址 |
| :--- | :--- | :--- | :--- |
| **Parallel MCP** | 联网搜索/读网页能力与 Muse 自带搜索重叠，免 key 模式也接不进来 | `Parallel MCP` | `parallel.ai/mcp` |
| **Grok X Search** | 可全站搜 X 热点，但需要 SuperGrok / X Premium 付费订阅，未订阅不值得为此单开 | `muse-grok-x-search` | `kgmkm/muse-grok-x-search` |
| **Scrapling** | 重型采集框架，带反检测定位；普通使用用不上，拿去采带账号平台还容易触发封号，不推荐新手碰 | `Scrapling` | `D4Vinci/Scrapling` |

---

## 四、装 Skill 前的审计清单

1. **先静态审计再安装**：检查脚本是否联网、会读写哪些文件、是否需要账号或付费。
2. **锁定版本**：尽量 pin 住具体版本，不要无条件跟随最新版；对陌生仓库不要直接执行一键安装命令。
3. **用真实任务验效**：装完拿一个实际任务跑一遍，没有明显增量就删掉，避免 skill 越堆越杂。
4. **守住账号安全底线**：不要把任何账号密码填进第三方页面。

## 更新日志

- **2026-12-17**：整理发布首批 11 项 Muse Skill 实测评估记录、装前审计清单与外部汇总页索引。
