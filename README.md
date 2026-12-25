# 雨课堂 AI 学习空间通用助手 (`yuketang-ai-helper`)

面向雨课堂新版 AI 学习空间（`https://www.yuketang.cn/ai-workspace/lms-graph/*`）的开源油猴（Tampermonkey）学习辅助脚本，支持**多课程自动适配、课程讲义与题库一键搜集、一课一隔离本地知识库检索、视频静音倍速连播与 AI 辅助解析**。

> 本项目开源地址：**[github.com/cococelecece-pixel/yuketang-ai-helper](https://github.com/cococelecece-pixel/yuketang-ai-helper)**（基于 [Niuwh/yuketang-jiaoben](https://github.com/Niuwh/yuketang-jiaoben) v3.1.3 二次开发与深度扩展，遵循 **GPL-3.0** 开源协议）。
> 如果这个脚本帮到了你的学习与复习，欢迎去 GitHub 点个 **[⭐ Star](https://github.com/cococelecece-pixel/yuketang-ai-helper)** 支持一下！有问题或建议也可以在 [Issues](https://github.com/cococelecece-pixel/yuketang-ai-helper/issues) 反馈。

---

## 核心功能

### 1. 一键「搜集资料」（讲义打包 + 题库整理）
- **讲义按章节打包为 ZIP**：
  - 自动遍历课程目录，按章节顺序归档全部 PDF / Word（`.docx`）/ 富文本讲义，零外部客户端依赖；
  - 内置 `pdf.js` 在浏览器本地免费抽取 PDF 文字层，在压缩包根目录自动生成 **`00_全套讲义纯文本.md`**（可直接搜索、做笔记或喂给 AI）与 **`00_讲义清单与缺失报告.md`**（自动标注原站空链接或纯图扫描版 PDF）。
- **练习题与官方正确答案导出**（双格式可选）：
  - **网页刷题版（`.html`）**：去重内嵌雨课堂加密字体，**免 AI 费用、100% 零错字、离线可开**；内置左侧章节目录、**只看错题**筛选、单/多选筛选、**隐藏答案刷题模式**与打印导出 PDF；
  - **纯文本版（`.md`）**：按上下文分批渲染加密题图并调用 DeepSeek 视觉还原纯文本，再**确定性拼回雨课堂官方标准答案**与顶部「错题速览」，便于全文检索或喂给 AI 复习；
  - **答案客观原则**：只记录官方标准答案（及已验证答对的作答），绝不混入 AI 猜测答案。
- **一键入库**：默认勾选「搜集完自动存入本课知识库」，无需二次导入。

### 2. 一课一隔离「本地知识库」（本地 RAG 辅助答题，省 Token 且更准）
- 基于浏览器 **IndexedDB**，严格以雨课堂班级 ID（`classroomId`）隔离存储，多门课程互不串课；
- 独立 **「知识库」** 入口支持点击多选或直接拖入已有资料：**`.md` / `.txt` / `.pdf` / `.docx` / 已导出的讲义 `.zip`**，并支持单课独立清空；
- 卡片实时展示本课已存讲义/原题数量、估算字数与总 Token、按需检索预估单题消耗，以及 DeepSeek API 返回的**真实累计 Token 用量**（含缓存命中数）；
- 答题时先本地毫秒级检索（**历史原题相似度匹配** + 保留正确选项文字防打乱顺序 + **中文 BM25 讲义段落召回**，每题仅传最相关 ~2K tokens 片段），相比直塞全文节省约 95% Token，且浮窗置顶展示命中的原题官方答案与参考讲义出处。

### 3. 作业辅助解析与视频连播
- **多课程通用**：自动识别当前课程名与章节名，动态注入学科通用专家提示词，支持自定义补充提示词；
- **默认安全「辅助解析」模式**：自动检测当前加密字体题目，给出 **50 字以内精简解析 + 置顶参考答案**，不自动点选、不自动提交，手动切题自动解析下一题（也可在设置中切换自动作答或关闭）；
- **新版播放器稳定倍速与静音**：兼容雨课堂 `xt_video_player` 的速度/音量监听与后台切标签保活，支持 1x–2x 静音连播；
- **暗夜舱可拖动浮窗**：深石墨毛玻璃护眼界面（Closed Shadow DOM 隔离），按住标题栏自由拖动（拖动时屏蔽 iframe 指针拦截不卡顿），位置自动记忆，双击标题栏复位回右下角。

---

## 零基础安装与使用教程（傻瓜版）

> 不会装？把下面这两行直接复制发给 **DeepSeek / 豆包 / Kimi / ChatGPT**，让 AI 一步步带你装：
> ```text
> 请读一下这个页面里的安装教程，一步一步手把手教我装好这个雨课堂脚本（每次只说一步，我做好了再说下一步）：
> https://greasyfork.org/zh-CN/scripts/612845
> ```

### 第 1 步：给浏览器装「篡改猴（Tampermonkey）」扩展
1. 推荐使用电脑版 **Edge** 或 **Chrome** 浏览器：
   - **Edge 用户**（国内无需梯子，最省心）：打开 [Edge 加载项商店](https://microsoftedge.microsoft.com/addons/) → 搜索 **Tampermonkey** → 点「获取」安装；
   - **Chrome 用户**：打开 [Chrome 应用商店](https://chromewebstore.google.com/) 搜索 **Tampermonkey** 安装，或到 [tampermonkey.net](https://www.tampermonkey.net/) 下载安装包；
   - **Firefox / Safari 等**：在对应扩展商店安装 Tampermonkey（或 Userscripts）。
2. **关键一步（Chrome / Edge 新版必看，否则脚本不生效！）**：
   - 地址栏打开扩展管理页（Chrome 输入 `chrome://extensions`，Edge 输入 `edge://extensions`）；
   - 先打开页面上的 **「开发者模式」** 开关；
   - 再点 **Tampermonkey** 卡片上的 **「详细信息」**，往下翻找到 **「允许运行用户脚本（Allow User Scripts）」** 并打开开关（若没有这一项，只要开启了开发者模式即可）。

### 第 2 步：一键安装本脚本
任选以下一种方式点击安装（**推荐方式一**，国内打开最稳、支持自动更新）：
- 👉 **方式一（Greasy Fork 推荐）**：打开 [Greasy Fork 脚本页](https://greasyfork.org/zh-CN/scripts/612845) → 点击绿色 **「安装此脚本」** → 在弹出的篡改猴页面再点一次 **「安装」**；
- 👉 **方式二（GitHub 直链）**：[点击安装 yuketang-ai-helper.user.js](https://raw.githubusercontent.com/cococelecece-pixel/yuketang-ai-helper/main/yuketang-ai-helper.user.js)。

### 第 3 步：打开雨课堂确认浮窗出现（这些功能不用填密钥就能用！）
1. 登录雨课堂，进入任意一门课的 **AI 学习空间** 页面（网址以 `https://www.yuketang.cn/ai-workspace/lms-graph/` 开头）；
2. 刷新页面，右下角出现深色 **「雨课堂助手」浮窗** 即安装成功（按住顶部标题栏可自由拖动，双击恢复右下角）；
3. **免 API Key 即可免费使用**：
   - 点 **「开始」**：自动静音倍速连播视频（支持后台切标签不暂停）；
   - 点 **「搜集资料」**：一键打包全课讲义 ZIP（自带 `00_全套讲义纯文本.md`），以及导出 **网页刷题版题库（`.html`）**（免 AI、离线刷题、筛选错题与隐藏答案）；
   - 点 **「知识库」**：拖入本课讲义 `.pdf` / `.docx` / `.md` / `.zip` 建立本地索引。

### 第 4 步（可选）：配置 DeepSeek API Key 开启 AI 辅助答题解析
如果你需要 **AI 辅助解析题目 / 导出纯文本版 `.md` 题库 / AI 自动讨论**：
1. 打开 [DeepSeek 开放平台](https://platform.deepseek.com/) 注册登录；
2. 左侧点 **「充值」** 充少量余额（配合本地知识库 + `deepseek-flash`，约 ¥0.3～¥1 可刷百题，充 5～10 元足够用一学期）；
3. 左侧点 **「API keys」** → **「创建 API key」** → 立即复制生成的 `sk-...` 密钥（只显示一次）；
4. 回到雨课堂浮窗点 **「设置」** → 粘贴到 **DeepSeek API Key** 输入框 → 答题模型选 `deepseek-flash`、答题思考选 `low`、作业模式保持默认「辅助解析」 → 点 **「保存设置」**；
5. 切回作业页点 **「开始」**，浮窗会自动解析当前题目并置顶参考答案，人工核对提交后切到下一题会自动继续解析（随时可点 **「停止」**）。

### 常见问题排查
- **右下角没出现浮窗？**
  1. 检查网址是否以 `https://www.yuketang.cn/ai-workspace/lms-graph/` 开头（旧版雨课堂页面暂不匹配）；
  2. 点击浏览器右上角篡改猴图标，确认脚本开关已打开；
  3. 回到第 1 步，确认扩展管理页已开启 **「开发者模式」** 和 **「允许运行用户脚本」**，然后重新刷新雨课堂页面。
- **提示「请先设置密钥」或请求报错？**
  确认已在浮窗「设置」中粘贴完整的 `sk-` 开头 DeepSeek API Key 且账户内有余额；如仅看视频或导出讲义/网页刷题版题库，可在「设置」中把作业模式改为「关闭」或直接使用「搜集资料」。

---

## 隐私与安全说明

- 本脚本完全运行在你的本地浏览器中，**无任何后端收集或遥测服务**；
- DeepSeek API Key 仅保存于本地 Tampermonkey 存储，仅在调用 AI 功能时通过 `GM_xmlhttpRequest` 直接发送至官方接口 `https://api.deepseek.com/chat/completions`；
- 知识库数据仅保存于本地浏览器 IndexedDB，可随时按课程清空。

## 免责声明

- 本项目仅供个人学习复习、课程资料整理与前端技术研究交流使用；
- 请合理合法使用，自觉遵守所在高校及雨课堂平台的相关管理规定，请勿将本脚本用于任何违规或学术不端用途；
- 自动跳过考试/签到/直播/问卷/投票类任务。

## 开源协议

本项目采用 [GNU General Public License v3.0](LICENSE) 开源协议。
上游致谢：[Niuwh/yuketang-jiaoben](https://github.com/Niuwh/yuketang-jiaoben)（原作者：风之子）。
