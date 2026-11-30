# ArmsBank：灰烬战线数据检索与展示系统

本项目使用 **Flask + PostgreSQL**，将《灰烬战线》角色、机体及相关数据整理为本地可查询的数据站。数据以随项目提供的 CSV 快照为准，可在本机运行，也可用 Docker 或 Render 部署；部署步骤见 [DEPLOY.md](DEPLOY.md)。

当前数据规模：266 名角色、552 台机体、28 个职能、15 组性格插件、33 组知性框架、495 组敌人（5265 个型号）、74 组阿兹班石（90 条）和 730 条机体弹药。

系统包含五类独立检索、角色名/编号/机体/技能模糊搜索、五维筛选、面板排序、角色详情与面板计算、立绘/技能/历史展示、背景音乐播放器，以及格纳库统计图表。支持白天/黑夜主题。

## 一、目录结构

```
armsbank_app/
├─ backend/
│  ├─ app.py                    Flask 路由、查询、面板数据与 CSV 补表逻辑
│  ├─ bootstrap.py              创建并初始化 characters / arms / jobs / arms_jobs
│  ├─ seed_source.py            初始化 source / arms_source 溯源表
│  └─ sql/                      PostgreSQL 建表与数据脚本（01–07）
├─ frontend/
│  ├─ templates/                base / index / character / stats / help 页面
│  └─ static/app.css            页面样式、白天/黑夜主题及响应式布局
├─ data/
│  ├─ armsbank_*.csv            角色、机体、职能、技能、装备、敌人等结构化快照
│  ├─ arms_images/              立绘文件（Normal / Battle，webp）
│  ├─ enemy_art/                敌人战斗贴图（webp）
│  ├─ bg/                       页面白天/黑夜背景图（11 张 webp）
│  ├─ nation/                   角色详情学联背景（6 张 webp）
│  ├─ music/                    背景音乐（当前 62 个 mp3）
│  └─ history/
│     ├─ pic/                   历史图片（当前 227 张）
│     └─ txt/                   历史文字（当前 237 份）
├─ requirements.txt             Flask、psycopg、gunicorn 依赖
├─ wsgi.py                      Gunicorn / Render / Docker 的 WSGI 入口
├─ Dockerfile / docker-compose.yml / render.yaml
├─ DEPLOY.md                    Docker、Render 与服务器部署说明
└─ README.md                    本文件
```

`.venv/` 是本地虚拟环境，已由 `.gitignore` 排除；首次使用时按下文创建。立绘、敌人贴图、页面背景、音乐和历史档案都作为静态文件从 `data/` 读取，不存入 PostgreSQL；数据库保存结构化数据及对应文件名/ID。

---

## 二、环境要求

- Python 3.10+
- PostgreSQL 13+
- 依赖：`pip install -r requirements.txt`（Flask 3.1.3、psycopg 3.3.6、gunicorn 23）

---

## 三、数据库初始化

先启动 PostgreSQL，并创建数据库 `armsbank_db`。数据库连接默认使用本机 `localhost:5432`、用户 `postgres`；如本机认证需要密码，请设置 `ARMSBANK_DB_PASSWORD`。

### 方式 A：Python + CSV（推荐，无需 psql）

在项目根目录执行（先按第四节创建 `.venv` 并安装依赖）：

```powershell
.venv\Scripts\python.exe backend\bootstrap.py
.venv\Scripts\python.exe backend\seed_source.py  # 建立数据来源与机体溯源表
```

`bootstrap.py` 创建并灌入四张基础表：`characters`、`arms`、`jobs`、`arms_jobs`。`seed_source.py` 会建立 `source` / `arms_source`，记录来源版本及机体来源关系。

### 方式 B：使用 psql 脚本

在项目根目录按顺序运行：

```bash
createdb -U postgres armsbank_db
psql -d armsbank_db -U postgres -f backend/sql/01_schema_base.sql
psql -d armsbank_db -U postgres -f backend/sql/02_arms_equip.sql
psql -d armsbank_db -U postgres -f backend/sql/03_arms_images.sql
psql -d armsbank_db -U postgres -f backend/sql/04_arms_skills.sql
psql -d armsbank_db -U postgres -f backend/sql/05_plugins_frameworks.sql
psql -d armsbank_db -U postgres -f backend/sql/06_azban_skills.sql
psql -d armsbank_db -U postgres -f backend/sql/07_source.sql
```

`01_schema_base.sql` 使用 psql 的 `\copy`，请从项目根目录执行，确保相对 CSV 路径正确。脚本结尾包含数据量核对。

### 应用自动补建的数据表

启动后，首页会请求 `/api/overview`。应用发现 CSV 驱动的表缺失时，会按需建表并导入数据，包括兵装、立绘映射、机体技能、插件、框架、敌人、敌人技能、阿兹班石和机体弹药。导入使用冲突忽略，重复访问不会重复插入。

`azban_skills` 没有对应 CSV，不会由应用自动创建；运行 `06_azban_skills.sql` 后，阿兹班石抽屉中的技能效果才可查询。数据溯源表可通过 `07_source.sql` 或 `backend/seed_source.py` 初始化。

---

## 四、启动

新环境按下列步骤启动；若已按上一节初始化过数据库，可跳过两条 `bootstrap.py` / `seed_source.py` 命令。Windows PowerShell 示例：

```powershell
cd C:\Users\example_one\Desktop\database\armsbank_app
py -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt

# PostgreSQL 需要密码时设置；若本机使用 trust / pgpass 认证，可省略
$env:ARMSBANK_DB_PASSWORD = "你的密码"

.venv\Scripts\python.exe backend\bootstrap.py
.venv\Scripts\python.exe backend\seed_source.py
.venv\Scripts\python.exe backend\app.py
```

打开 <http://127.0.0.1:5000>。`backend/app.py` 是本机开发服务器入口；部署环境使用 `wsgi:application`，WSGI 入口默认会尝试初始化基础表。生产部署不要使用 Flask 的开发服务器，Docker / Render 用法见 [DEPLOY.md](DEPLOY.md)。

### 数据库连接配置

连接参数通过环境变量覆盖，默认连接本机数据库：

| 变量 | 默认值 / 说明 |
| --- | --- |
| `ARMSBANK_DB_HOST` | `localhost` |
| `ARMSBANK_DB_PORT` | `5432` |
| `ARMSBANK_DB_NAME` | `armsbank_db` |
| `ARMSBANK_DB_USER` | `postgres` |
| `ARMSBANK_DB_PASSWORD` | 未设置时交给 PostgreSQL 客户端按本机认证配置处理 |
| `PORT` | `5000`（开发服务器）；部署入口按平台配置 |
| `ARMSBANK_AUTO_BOOTSTRAP` | WSGI 入口默认 `1`；设为 `0` 可关闭自动初始化 |
| `ARMSBANK_DATA_DIR` | 基础 CSV 目录，默认 `data/` |

### 静态资源目录

默认资源都在 `data/`。需要把资源放到其它目录时，可用以下环境变量覆盖；这些文件缺失时，相应图片/音乐/历史内容无法显示，其它查询功能仍可运行。

| 环境变量 | 默认目录 |
| --- | --- |
| `ARMSBANK_IMAGE_DIR` | `data/arms_images/` |
| `ARMSBANK_ENEMY_ART_DIR` | `data/enemy_art/` |
| `ARMSBANK_BG_DIR` | `data/bg/` |
| `ARMSBANK_NATION_DIR` | `data/nation/` |
| `ARMSBANK_MUSIC_DIR` | `data/music/` |
| `ARMSBANK_HISTORY_DIR` | `data/history/` |

---

## 五、功能

| 页面 / 接口 | 说明 |
| --- | --- |
| `/` | 五个独立分区：角色、性格插件、知性框架、敌人、阿兹班石；顶部搜索框按当前分区查询 |
| `/?cat=plugin&q=...` 等 | `cat` 选择分区，`q` 保存关键词；插件、框架按基础名合并档位，敌人按基础名合并型号 |
| `/?nation=...&body=...&arms=...&ammo=...&rarity=...&sort=hp&dir=desc` | 角色库筛选、面板排序；条件写入 URL，可复制链接分享 |
| `/c/<charid>` | 角色详情：变体切换、职能切换、面板实时计算、技能与立绘展示；可显示已有历史档案 |
| `/stats` | 格纳库统计图表页 |
| `/help` | 内置使用帮助、数据来源和面板口径说明 |
| `GET /api/search?q=` | 按角色名/编号、机体名/编号和机体三类技能名模糊搜索 |
| `GET /api/character/<charid>` | 返回单个角色的机体、职能、技能、立绘映射和弹药数据 |
| `GET /api/overview` | 首页数据规模与 CSV 驱动表的就绪状态 |
| `GET /api/stats` | 角色、机体、弹药和专属阿兹班石的统计数据 |
| `GET /api/jobs`、`/api/plugins`、`/api/frameworks`、`/api/enemies`、`/api/azbans` | 各类字典数据及分组条目 |
| `GET /api/skill?name=` | 查询阿兹班石技能效果（需先初始化 `azban_skills`） |
| `GET /api/music`、`GET /music/<filename>` | 返回曲目列表并提供 mp3 音频 |
| `GET /api/history/<charid>`、`GET /history/<filename>` | 查询角色历史档案及其图片 |
| `/img/`、`/enemy_art/`、`/bg/`、`/nation/` | 提供立绘、敌人贴图、页面背景和学联背景静态文件 |

**白天 / 黑夜主题与背景**：顶部按钮切换主题，选择保存在浏览器本地；页面从对应主题的背景图中随机选图，角色详情也会按学联使用背景图。

**背景音乐播放器**：左下角 `♪` 按钮打开曲目抽屉。曲目从 `data/music/` 扫描，当前仓库有 62 个 mp3，按文件名前缀排序；可选择曲目、播放或暂停。切换页面时会尝试恢复曲目和播放进度，状态保存在当前浏览器会话中。

**角色历史档案**：详情页底部按角色 ID（如 `DOL1001`）查找 `data/history/pic/` 图片和 `data/history/txt/` 文字；当前目录有 227 张图片、237 份文字。图片和文字可分别存在，角色没有任何对应文件时整块不显示。档案内容标注来源为维基百科。

详情页的交互：

- **立绘**：默认 Normal，点一下切 Battle。两种图比例差异很大（竖/横），
  所以框高固定 520px、宽度随图片比例自适应，避免 Battle 被压成一条。
- **变体**：原型 / 改型 / 特改型 标签切换，立绘和数值一起换。
- **职能**：标签切换，13 项面板**实时重算**，鼠标悬停能看到「本体 + 兵装 + 职能」的拆分。
- **技能**：职能技能单独一块（跟着职能变），其余技能（专属/DOLLS/改造）合并一块且不标注类型；
  名称常显，描述默认折叠，点击展开。

插件 / 框架分区的交互：

- **分区不混**：五个分区各自独立查询，插件区不会搜到角色，框架区不会搜到插件，敌人/阿兹班石区也不会混进别的。
- **按基础名合并**：`狂热Ⅰ~Ⅴ` 在列表里是一张卡，卡上标「5 档」；点开后在抽屉顶部用 Ⅰ~Ⅴ 按钮切档，
  数值随档位变。
- **右侧抽屉**：从右边滑出 420px 面板（窄屏占满），点遮罩或按 Esc 关闭；列表不动、不跳页。
- **插件**：卡片上只标等级 **+N**（类型不放在卡片上），副标题是属性加成；点开抽屉才看到「类型 N（颜色）· 等级 +N」，下面列 7 类百分比加成（命中/机动/幸运/装甲/贯通/暴击概率/暴击伤害）与说明。等级就是插到框架上贡献的那个 +N，**与名字里的 Ⅰ~Ⅴ 无关**（狂热Ⅰ 是 1、英勇Ⅰ 是 2、愤怒Ⅰ 是 0）。
- **框架**：固定 5 格插槽，每格标它**限定装哪一类插件**（`0` = 不限类型，任选）；下面是**升级阶梯**——第 Ⅰ/Ⅱ/Ⅲ 级各自要求「某类插件的等级累计到多少」，插满够数就升级，级数上限 = 阶梯行数。再往下是附带被动技能名和完整的被动效果文本。
- **敌人**：以上三类之外还有一个「敌人」分区，495 组 / 5265 条（同名不同 Lv 合成一张卡，卡上标「N 型」和最高 Lv）。搜索**只匹配名称**（子串，不分大小写）。抽屉里是战斗贴图 + 9 项数值（生命值/装甲/机动/对地火力/对空火力/命中/贯通/幸运/反应值）+ 主动/被动技能（名字、AP/CP、描述），顶部「型号」下拉切 Lv。
- **阿兹班石**：74 组 / 90 条。通用石在卡上标「体型 + 兵种」（如「重型 · 战斗机」），专属石标「专属 · 角色名」；同名不同档（`LF-α/β/θ型`）合成一张卡，卡上标「N 型」。抽屉里用 α/β/θ 按钮切档，下面是 11 项属性加成、替换技能（`旧 → 新`）、新增技能，以及「专属：某机体」/「通用：某体型某兵种」的适用范围。**技能名可以直接点**——旧技能、新技能、新增技能都能点，点一下就地展开效果原文（带 AP / CP / 伤害 / 目标），再点收起；效果原文存在 `azban_skills` 表里（由 `sql/06_azban_skills.sql` 建）。
- **角色库分组筛选**：角色分区支持五个维度：学联、体型、兵种、弹药和星级；各维度可组合使用，菜单显示当前结果中的匹配数。筛选与关键词搜索叠加，筛选和排序都在已取回的角色结果上即时完成。
- **角色库排序**：可按生命、装甲、机动、对地火力、对空火力、命中或贯通排序，并切换升序/降序。排序使用角色默认展示机体与职能计算出的面板值；缺少面板数据的角色排在最后。
- **链接与返回**：关键词、分区、筛选条件、排序字段和方向会同步到地址栏。打开角色详情时保留当前查询参数，浏览器回退和详情页「← 返回搜索」都会返回相同的筛选与排序状态。

---

## 六、搜索规则

| 分区 | 搜什么 |
| --- | --- |
| 角色 | 角色名、角色编号、机体名、机体编号，以及机体上的 **专属技能 / DOLLS 技能 / 改造技能** 名称（子串，不分大小写） |
| 性格插件 | 只匹配插件名称 |
| 知性框架 | 只匹配框架名称 |
| 敌人 | 只匹配敌人名称 |
| 阿兹班石 | 只匹配阿兹班石名称 |

- 角色分区的技能搜索**只覆盖机体上的三类技能**：`arms.exclusive_skill`（专属）、
  `arms.dolls_skill`（DOLLS）、`arms.arms_skill`（改造），**不含职能技能**——
  职能技能在 `arms_skills` 里跟着职能走，不参与搜索。
- 多个词用空格分开是「且」的关系：每个词都要命中（名字、编号、机体名或技能名都算）。
- 命中技能时，卡片名字下面会多一行「技能 专属 · xxx / 改造 · yyy」，一眼看出来是因为哪个技能搜到的。
- 排序：名字直接命中的排前面，其余按机体名命中数、技能命中数、稀有度排。
- 搜索与筛选是叠加关系：先按关键词（含技能名）搜，再在结果里按维度缩小。

---

## 七、数值口径（这是复刻的关键）

站点面板 = **本体值 + 兵装值 + 职能修正**，三者分三类计算：

```
生命 / 对地火力 / 对空火力 / 装甲 / 贯通   = 本体 + 兵装 + trunc(兵装 × 职能%)
命中 / 机动 / 幸运 / 暴击概率 / 暴击伤害   = 本体 + 兵装 + 职能定值
反应值                                     = 兵装（本体不参与）
```

- 库里只存「本体」和「兵装」两份原料，**最终面板不落库**，前端按上式实时算——
  职能一换整张表跟着变，不需要回写数据库。
- 兵装口径：Lv100、改造全开、每个槽位选最强的已解锁部件。
- 暴击概率取兵装（站点原始数据里机体的暴击概率字段是 0，实际值由兵装给出）。
- CP 恢复率站点本身未参与计算，只记录不展示。

---

## 八、SQL 与数据库实现

**数据库初始化脚本**位于 `backend/sql/`：`01`–`07` 分别覆盖基础表、兵装、立绘、机体技能、插件/框架、阿兹班石技能以及数据溯源。基础表也可用 `backend/bootstrap.py` 从 CSV 初始化，CSV 驱动的补充表由应用按需建立。

**实现位置**：SQL 查询与 CSV 补表在 `backend/app.py`，基础表初始化在 `backend/bootstrap.py`；筛选和排序交互在 `frontend/templates/index.html`，详情页面板计算在 `frontend/templates/character.html`。

| SQL 技术 | 用在哪 |
| --- | --- |
| 多表 `LEFT JOIN` | 机体查询一次连 `arms` + `arms_equip` + `arms_images` |
| `CASE … ORDER BY` | 原型 / 改型 / 特改型 固定顺序 |
| `ILIKE … ESCAPE` + 参数化 | 模糊搜索（值走占位符，不拼字符串，防注入） |
| `EXISTS` 子查询 | 按机体名搜角色（角色名没命中时，用其机体名兜底） |
| `ANY(%s)` 数组参数 | 一次查多台机体的技能，避免 N+1 |
| `to_regclass()` | 探测表是否存在，缺表自动补建 |
| `CREATE TABLE IF NOT EXISTS` + `ON CONFLICT DO NOTHING` | 幂等建表灌数，重启不重复插入 |
| `regexp_replace` / `unnest` / `string_to_array` | 把 `"2 / 3"` 拆成 `arms_jobs` 关联行 |
| 主键 / 外键 / 索引 | `charid`、`armsid`、`(arms_skills 复合主键)`、`arms(charid)`、`plugins(base_name)`、`frameworks(base_name)` |
| 分组聚合（Python 侧） | 75/109 条按 `base_name` 归组成 15/33 张卡，`ORDER BY base_name, tier` 保证档位有序 |

---

## 九、查询是怎么执行的

两条查询路径，机制完全不同——这也是「数据库不是遍历找关键字」最直观的说明。

### 9.1 一条 SQL 的两种走法

| | 详情页取机体 | 搜索框 |
| --- | --- | --- |
| SQL | `WHERE a.charid = %s` | `WHERE c.name ILIKE '%KV%'` |
| 访问方式 | 主键 B-tree 索引查找（Index Scan） | 顺序扫描（Seq Scan） |
| 复杂度 | O(log n) | O(n) |
| 本项目数据量 | 552 行 → 约 0.1 ms | 266 行 → 约 0.3 ms |
| 能否靠加索引变快 | 已经是索引 | 普通索引无效，需 pg_trgm |

### 9.2 精确查询：B-tree 不是「逐行比对」

`charid text PRIMARY KEY` 除了约束唯一，PostgreSQL 还会在同一次建表里建一棵**有序 B 树**。
查 `charid = 'DOL1001'` 时，从根页开始按字典序折半下沉，3~4 层就定位到目标行所在的页——
不是把 266 行读一遍再逐个比对。

`LEFT JOIN arms_equip e ON e.armsid = a.armsid` 同理：规划器会选择**嵌套循环连接（Nested Loop）**，
对每台机体拿 `armsid` 去兵装表的主键索引里查一次。552 台机体 = 552 次索引探查，
而不是把两张表并排逐行比对。

### 9.3 模糊查询：这里真的在逐行匹配

`ILIKE '%KV%'` 的模式串前面带 `%`，而 B 树只能做**左前缀**检索（`LIKE 'KV%'` 能用索引），
前面一出现通配符就失效，只能全表**顺序扫描**，逐行跑模式匹配。

数据量小的时候这恰恰是最优解：读 266 行的成本远低于「走索引 + 回表」。
所以这不是遗漏，是有意的取舍。

### 9.4 自己验证（两条命令）

```sql
-- ① 精确查询：预期 Index Scan
EXPLAIN ANALYZE
SELECT * FROM arms WHERE charid = 'ARM100101';

-- ② 模糊查询：预期 Seq Scan
EXPLAIN ANALYZE
SELECT * FROM characters WHERE name ILIKE '%KV%';
```

输出大致长这样（具体耗时随机器不同）：

```
Index Scan using arms_pkey on arms  (cost=0.28..8.29 rows=1 width=...)
                                    (actual time=0.015..0.016 rows=1 loops=1)
  Index Cond: (armsid = 'ARM100101'::text)
Planning Time: 0.083 ms
Execution Time: 0.031 ms
```

```
Seq Scan on characters  (cost=0.00..12.66 rows=2 width=...)
                        (actual time=0.008..0.061 rows=2 loops=1)
  Filter: (name ~~* '%KV%'::text)
  Rows Removed by Filter: 264        ← 逐行比对，扫了全部 266 行
Execution Time: 0.089 ms
```

几个读法：

- `Index Scan` / `Seq Scan` —— 有没有用上索引；
- `Rows Removed by Filter` —— 模糊查询逐行淘汰的行数，接近表的总行数就说明是全表扫；
- `cost` 是估算代价，`actual time` 是实测耗时；
- 表很小的时候规划器可能**主动放弃索引**（估算全表扫更便宜）。看到精确查询也走 Seq Scan
  不一定是坏事，表变大后它会自动切回索引。

加分项，再跑一条 JOIN：

```sql
EXPLAIN ANALYZE
SELECT a.armsid, a.name, e.hp
FROM arms a
LEFT JOIN arms_equip e ON e.armsid = a.armsid
WHERE a.charid = 'DOL1001';
```

预期能看到 `Nested Loop` 加两次 `Index Scan`，说明连接不是靠「两边全扫再比对」完成的。

### 9.5 让 `%词%` 也能用索引：pg_trgm

数据量涨到十万级时，顺序扫描才会成为瓶颈。PostgreSQL 提供**三元组倒排索引**：

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE INDEX characters_name_trgm ON characters USING gin (name gin_trgm_ops);
```

原理：把字符串切成连续 3 字符片段（`KV-85` → `kv-`、`v-8`、`-85`）建倒排表，
「包含 KV」就变成「哪些行的三元组里出现过 `kv-`」，先用索引缩小候选集再逐行确认。

本项目（266 + 552 行）用不到，属于可选优化，写在报告里体现「知道瓶颈在哪、怎么解决」即可。

### 9.6 为什么参数化查询更安全

代码里所有值都走 `%s` 占位符，SQL 文本与值分两次送到服务器：
服务器先把**结构**编译成执行计划，再把值绑上去。值永远不会被当成语法解析——
搜 `' OR 1=1 --` 只会被当作一个普通字符串去匹配。

### 9.7 本项目建的索引

| 索引 | 表 | 被谁用到 |
| --- | --- | --- |
| 主键 | `characters(charid)` | 详情页、搜索里的 `EXISTS` 子查询 |
| 主键 | `arms(armsid)` | `LEFT JOIN` 兵装/立绘、`ANY(%s)` 批量取技能 |
| 主键 | `jobs(jobid)` | 每次打开页面都会 `SELECT * FROM jobs` |
| 主键 | `arms_equip` / `arms_images` / `arms_skills` | `LEFT JOIN` 的连接键 |
| 复合主键 | `arms_jobs(armsid, jobid)` | 机体 → 职能的关联 |
| 普通索引 | `arms(charid)` | 按角色取全部机体（原型/改型/特改型） |

## 十、数据表清单（14 张业务表 + 2 张溯源表）

### 总览

| # | 表名 | 含义 | 行数 | 谁建的 |
| --- | --- | --- | --- | --- |
| 1 | `characters` | 角色 | 266 | `backend/sql/01_schema_base.sql` / `backend/bootstrap.py` |
| 2 | `arms` | 机体（本体值） | 552 | 同上 |
| 3 | `jobs` | 职能（百分比 / 定值） | 28 | 同上 |
| 4 | `arms_jobs` | 机体 × 可用职能 | 1179 | 同上（从 `arms.available_job_ids` 派生） |
| 5 | `arms_equip` | 兵装值 | 552 | `backend/sql/02_arms_equip.sql` 或应用按 CSV 补建 |
| 6 | `arms_images` | 立绘文件名 | 552 | `backend/sql/03_arms_images.sql` 或应用按 CSV 补建 |
| 7 | `arms_skills` | 机体技能 | 6833 | `backend/sql/04_arms_skills.sql` 或应用按 CSV 补建 |
| 8 | `plugins` | 性格插件档位 | 75 | `backend/sql/05_plugins_frameworks.sql` 或应用按 CSV 补建 |
| 9 | `frameworks` | 知性框架档位 | 109 | 同上 |
| 10 | `enemies` | 敌人型号 | 5265 | 应用按 `data/armsbank_敌人表.csv` 补建 |
| 11 | `enemy_skills` | 敌人技能字典 | 2052 | 应用按 `data/armsbank_敌人技能表.csv` 补建 |
| 12 | `azbans` | 阿兹班石 | 90 | 应用按 `data/armsbank_阿兹班石表.csv` 补建 |
| 13 | `arms_ammo` | 机体 × 弹药 | 730 | 应用按 `data/armsbank_机体弹药表.csv` 补建 |
| 14 | `azban_skills` | 阿兹班石技能效果 | 317 | `backend/sql/06_azban_skills.sql` |
| 15 | `source` | 数据来源及版本信息 | 1 | `backend/sql/07_source.sql` / `backend/seed_source.py` |
| 16 | `arms_source` | 机体与来源的对应关系 | 552 | 同上 |

> `enemies` 的 5265 行按基础名合并为 495 组；`azbans` 的 90 条合并为 74 组。除 `azban_skills` 与溯源表外，页面使用的数据表均可从 CSV 初始化。只有执行 `06`、`07` 或相应 Python 脚本后，阿兹班石技能表和溯源表才会存在。

### 字段

#### 1. `characters` —— 角色（主键 `charid`，text）

`charid`(PK) · `name` · `rarity`（1–3 星）· `affiliation`（学联，可能带「（可选：…）」）· `college`（学院）· `number`（编号）· `description` · `arms_count` · `variants`（“原型:ARM100101 / 改型:…”）· `arms_ids`（冗余列，应用未使用）

#### 2. `arms` —— 机体（主键 `armsid`，text；`charid` 外键 → `characters`，`ON DELETE CASCADE`）

- 身份：`armsid` · `name` · `charid` · `variant`（原型 / 改型 / 特改型）· `number` · `arms_type`（坦克 / 火炮 / 歼击车 / 防空炮 / 战斗机 / 攻击机 / 轰炸机）· `size`（轻型 / 中型 / 重型）· `available_job_ids`（文本，如 “2 / 3”）
- 本体面板：`hp` · `armor` · `mobility` · `ground_fire` · `air_fire` · `hit` · `penetration` · `luck` · `reaction` · `crit_chance` · `crit_damage` · `ap` · `cp_recovery` · `presence`（页面不展示）
- 技能名：`exclusive_skill` · `dolls_skill` · `arms_skill`

索引 `arms_charid_idx`。共 25 列。页面上的最终面板 = 本体 + 兵装 + 职能，实时算，不落库。

#### 3. `jobs` —— 职能（主键 `jobid`，integer）

`jobid`(PK) · `name` · `level`
百分比项（乘在**兵装值**上）：`hp_pct` · `ground_fire_pct` · `air_fire_pct` · `armor_pct` · `penetration_pct`
定值项（直接相加）：`hit` · `mobility` · `luck` · `crit_pct` · `crit_damage_pct`
`presence`（站点是覆盖赋值）· `cp_recovery_pct`（站点计算未用，只记录）· `skills`（职能技能名，“ / ” 分隔）

#### 4. `arms_jobs` —— 机体 × 职能（复合主键 `(armsid, jobid)`，两端外键 CASCADE）

只有两列，索引 `arms_jobs_job_idx`。

#### 5. `arms_equip` —— 兵装（主键 `armsid`）

`armsid`(PK) · `hp` · `power_ag` · `power_aa` · `armor` · `dodge` · `hit` · `penetration` · `luck` · `reaction` · `crit_chance` · `crit_damage`（全 integer，默认 0）

#### 6. `arms_images` —— 立绘文件名（主键 `armsid`）

`armsid`(PK) · `normal_file` · `battle_file`（文件名，图片本身在 `data/arms_images/`）

#### 7. `arms_skills` —— 机体技能（复合主键 `(armsid, kind, jobid, skillid)`）

`armsid` · `kind`（其他 / 职能）· `jobid`（0 = 非职能技能）· `skillid` · `name` · `description` · `ap` · `cp` · `damage` · `seq`（排序）

#### 8. `plugins` —— 性格插件（主键 `itemid`）

`itemid`(PK) · `base_name` · `name` · `tier`（Ⅰ–Ⅴ）· `rarity` · `skill_level` · `slot_type` · `hitp` · `dodgep` · `luckp` · `armorp` · `armorpenetrationp` · `critical` · `critdamage` · `description`
索引 `plugins_base_idx`（`base_name`）。

#### 9. `frameworks` —— 知性框架（主键 `itemid`）

`itemid`(PK) · `base_name` · `name` · `tier` · `rarity` · `skill_level` · `char_level_req` · `lock_types` · `unlock_levels` · `passive_name` · `description`
索引 `frameworks_base_idx`。

#### 10. `enemies` —— 敌人（主键 `enemyid`，21 列）

`enemyid`(PK) · `base_name` · `name` · `level` · `class_id` · `class_name` · `rarity` · `is_boss` · `hp` · `armor` · `dodge` · `ag_power` · `aa_power` · `hit` · `penetration` · `luck` · `reaction` · `ap` · `skill_ids` · `skin_id` · `description`

#### 11. `enemy_skills` —— 敌人技能（主键 `skillid`）

`skillid`(PK) · `name` · `skill_type` · `role`（用途）· `ap_cost` · `cp_cost` · `damage` · `description`

#### 12. `azbans` —— 阿兹班石（主键 `itemid`，26 列）

`itemid`(PK) · `name` · `base_name` · `tier` · `class_id` · `class_name` · `body` · `exclusive`（1 = 专属）· `arms_id` · `char_name`
11 项加成：`hp` · `power_ag` · `power_aa` · `armor` · `hit` · `dodge` · `penetration` · `luck` · `reaction` · `ap_recovery` · `cp_recovery`
其它：`add_skills` · `repl_skills` · `rebate`（返还 50）· `icon` · `description`

#### 13. `arms_ammo` —— 机体 × 弹药（复合主键 `(armsid, ammo)`）

一台机体最多两种弹，所以独立成小表，`characters` 里不存弹药。`ammo` ∈ 通常弹 / 穿甲弹 / 高爆弹 / 燃烧弹。

#### 14. `azban_skills` —— 阿兹班石技能效果（主键 `name`，text）

`name`（技能名，唯一）· `description`（效果原文）· `ap` · `cp` · `damage`（伤害 %）· `target`（目标）
阿兹班石「替换技能」的新旧名字和「新增技能」都在这里，前端点技能名时按名字查这一行。

#### 15. `source` —— 数据来源（主键 `source_id`）

`source_id` · `name` · `url` · `version` · `license`，记录来源名称、链接、快照版本及使用说明。

#### 16. `arms_source` —— 机体来源关联（复合主键 `(armsid, source_id)`）

`armsid` · `source_id` · `original_id` · `original_url` · `fetched_at`；关联机体与来源，支持记录原始标识及获取时间。

### 关系

```
characters 1 ──< arms 1 ──< arms_jobs >── 1 jobs
                   ├── 1:1 arms_equip
                   ├── 1:1 arms_images
                   ├── 1:n arms_skills
                   └── 1:n arms_ammo
source 1 ──< arms_source >── 1 arms
jobs / plugins / frameworks / enemies / enemy_skills / azbans   独立字典表
```

### 一条 SQL 核对全库

以下查询适用于完整初始化之后（CSV 驱动的表需先由首页/API 触发补建）：

```sql
SELECT 'characters' 表, count(*) 行 FROM characters
UNION ALL SELECT 'arms',         count(*) FROM arms
UNION ALL SELECT 'jobs',         count(*) FROM jobs
UNION ALL SELECT 'arms_jobs',    count(*) FROM arms_jobs
UNION ALL SELECT 'arms_equip',   count(*) FROM arms_equip
UNION ALL SELECT 'arms_images',  count(*) FROM arms_images
UNION ALL SELECT 'arms_skills',  count(*) FROM arms_skills
UNION ALL SELECT 'plugins',      count(*) FROM plugins
UNION ALL SELECT 'frameworks',   count(*) FROM frameworks
UNION ALL SELECT 'enemies',      count(*) FROM enemies
UNION ALL SELECT 'enemy_skills', count(*) FROM enemy_skills
UNION ALL SELECT 'azbans',       count(*) FROM azbans
UNION ALL SELECT 'arms_ammo',    count(*) FROM arms_ammo
UNION ALL SELECT 'azban_skills', count(*) FROM azban_skills
UNION ALL SELECT 'source',       count(*) FROM source
UNION ALL SELECT 'arms_source',  count(*) FROM arms_source
ORDER BY 1;
```

完整数据集预期行数依次为：266 / 552 / 28 / 1179 / 552 / 552 / 6833 / 75 / 109 / 5265 / 2052 / 90 / 730 / 317 / 1 / 552。

## 十一、数据来源

| 环节 | 内容 |
| --- | --- |
| 数据整理 | 以灰烬战线游戏内数据核对字段与数值，并结合 ArmsBank 情报枢纽提供的 JSON 数据整理为本地 CSV 快照 |
| 上游项目 | [ArmsBank 灰烬战线情报枢纽](https://arms-bank.com/)；本项目不在运行时请求上游服务 |
| 本地版本记录 | `source` 表记录来源名称、链接和版本；当前初始化脚本使用 `v2026-11`，关联关系保存在 `arms_source` |
| 面板算法 | `backend/app.py` 与 `frontend/templates/character.html` 按本体值、兵装值和职能修正实时计算；最终面板不落库 |
| 静态资源 | 立绘、敌人贴图、页面/学联背景、mp3 与历史图文从 `data/` 文件目录读取 |

数据是随仓库提供的离线快照，不会自动从游戏或 ArmsBank 更新。更新数据时需要替换/整理 `data/` 中的 CSV，并按项目初始化方式更新数据库。

## 十二、已知限制

- 只读站点，没有用户系统与增删改界面。
- `data/` 静态资源约 0.55 GiB；其中立绘 1091 张 webp 约 127 MB，62 个背景音乐 mp3 约 354 MB。
- 数据是经游戏内核对并结合 ArmsBank JSON 离线清洗的快照，上游更新后需要重新整理 CSV 并更新数据库。
