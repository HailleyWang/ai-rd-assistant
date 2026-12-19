# 同类项目分析｜DeepWiki-Open 怎样从问题找到代码

我选了 [AsyncFuncAI/deepwiki-open](https://github.com/AsyncFuncAI/deepwiki-open)。上次调研的飞书、Jira 和 PLM 系统可以观察团队怎样分工。这次我想顺着一个更具体的问题读代码：当工程师问“预览画面在哪里缩放”时，系统怎么找到文件，又怎么知道显示的行号是对的？

**结论**　可以借用它按文件组织检索结果、回到源文件核对引用的做法。但我用一个四行样例发现，即使第二行代码根本不存在，定位函数仍可能返回一段行号。因此，研发助手需要单独检查引用内容是否完整匹配。

## 一、项目背景与维护情况

[查看源码快照](https://github.com/AsyncFuncAI/deepwiki-open/tree/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d) · 2026 年 12 月 19 日读取 · 提交 `dacfbed4ae4bcae2ef008fcf85770ab23197aa1d`。本文分析这个开源仓库，未将其他同名服务的价格或客户数据计入。

|问题|公开材料能说明什么|
|---|---|
|谁在用、解决什么问题|从[产品说明](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/README.md#L5-L15)看，主要面向需要读懂陌生项目的开发者和文档维护者。输入仓库后可以生成 Wiki、图解和代码导览。与我的项目重合的是找到相关实现并读懂上下文。|
|怎么交付、谁承担成本|采用 [MIT 许可](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/LICENSE)，提供 [Docker Compose](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/docker-compose.yml#L1-L18) 和 [Helm 部署方式](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/README.md#L28-L44)。自建方承担运行、存储和模型调用成本。README 列有赞助入口及 Grok Wiki 下载链接，无法据此判断收入、盈利或付费人数。|
|谁在维护|AsyncFuncAI 组织托管。最近 12 次提交可见 Manoj Kumar、Andrew Chen、Lucas Barros 等多位作者。提交作者不一定是长期维护人，公开记录不能证明客服响应时间。|

### 最近改了什么

在默认分支读取最近 12 条 Git 记录，以提交时间的 UTC 日期统计。11 月 7 日至 26 日有 10 条，12 月 18 日有 2 条，中间 21 天没有新记录。可见近期仍有维护，更新集中在个别日期。样本只有 12 条，不外推全年频率。

|日期（UTC）|提交|变化及与本项目的关系|
|---|---|---|
|12 月 18 日|[dacfbed](https://github.com/AsyncFuncAI/deepwiki-open/commit/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d)|处理 Gemini 流中缺少文本的片段，避免中断回答。返回完整性需要单独测试。|
|12 月 18 日|[16575c7](https://github.com/AsyncFuncAI/deepwiki-open/commit/16575c7664213539cfaae892f1960d495f7c65b3)|保留页面末尾代码块的结束标记，避免示例显示异常。|
|11 月 26 日|[327da97](https://github.com/AsyncFuncAI/deepwiki-open/commit/327da9735eac38b2a035c5e319872a14ce96e1a7)|代码导览支持读取 GBK 源文件。老项目里的中文注释可能使用不同编码，检索和展示需要一致。|

## 二、从提问到打开原文

想了解整个项目，可以从 Wiki 看模块关系；已经知道要问什么，可以在 Ask 里提问；需要沿代码继续读，可以用 Codemap 查看分步导览。后两条路径共享检索思路，处理引用的方式有区别。

```mermaid
flowchart TD
    A["开发者选仓库，提出问题"] --> B["读取文件、切片、建立或复用索引"]
    B --> C["检索相关代码片段"]
    C --> D["Ask 按文件组织上下文"]
    D --> E["模型生成回答，逐段返回"]
    D --> F["输入超限时可能省略检索内容重试"]
    C --> G["Codemap 生成导览提纲并补图"]
    G --> H["程序回到源文件查找引用片段"]
    H --> I["开发者打开文件核对"]
    E --> I
    F --> I
    style F fill:#fff2e5,stroke:#dd701c,color:#272727
```

AI 用于把内容转为便于比较的向量、根据相关片段组织回答，以及生成导览与图解。文件读取、索引查询、字符串定位由程序执行。开发者仍需选对仓库、核对版本和调用处，并决定是否试接。在这两条路径里，我没有看到自动在目标设备上执行 4K 性能测试的步骤。

## 三、沿入口读源码

下表的链接都固定在同一提交。可以从前端开始，也可以直接打开第 5 行，观察检索结果怎样进入模型。

|模块|源码位置|作用与下一步|
|---|---|---|
|1. 依赖和服务入口|[package.json](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/package.json#L12-L19) · [pyproject.toml](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/api/pyproject.toml#L10-L22) · [main.py](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/api/main.py#L50-L72)|前端用 Next.js、React。Python 服务用 FastAPI 注册路由，依赖包含 AdalFlow 和 FAISS。|
|2. 提问与传输|[Ask.tsx](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/src/components/Ask.tsx#L448-L536) · [chat.py](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/api/routers/chat.py#L20-L40)|页面建立 WebSocket，失败时可转 HTTP。后端检查最后一条是否为用户消息，再调用 research_chat，逐段发回结果。|
|3. 准备仓库|[repo.py](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/api/routers/repo.py#L23-L40) · [research.py](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/api/services/research.py#L37-L116)|可提前准备索引。进入问答时也会检查索引并准备检索器，已有缓存可复用。|
|4. 切片和检索|[pipeline.py](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/api/rag/pipeline.py#L178-L250) · [FAISS 初始化](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/api/rag/rag.py#L232-L246) · [查询](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/api/rag/rag.py#L304-L333)|切片器在父文件中查找片段并记录起止行，找不到时可缺失行号。查询返回索引编号，程序取回对应文档。|
|5. 组织证据|[research.py](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/api/services/research.py#L153-L208)|调用 rag.acall，按文件路径合并片段。有行号就附在片段前。检索无结果和检索报错都可能让上下文为空。|
|6. 提示词与模型|[普通问答模板](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/api/prompts.py#L153-L169) · [拼装函数](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/api/chat/_prompts.py#L6-L31) · [Gemini 调用](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/api/chat/_stream.py#L304-L333)|系统模板规定任务和语言，拼装函数加入历史、原文和问题。以 Gemini 为例，模型客户端异步生成并逐段读取。|
|7. 代码导览|[生成流程](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/api/services/codemap.py#L220-L307) · [引用定位](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/api/services/codemap.py#L174-L218)|先生成提纲，再补图。最后读源文件，尝试改写引用行号。这个校验属于导览分支，不能假定普通问答也执行了它。|
|8. 测试与部署|[会话测试](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/tests/backend/services/test_research_chat.py#L63-L93) · [流式测试](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/tests/unit/test_chat.py#L61-L89) · [容器配置](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/docker-compose.yml#L1-L18)|检查请求之间的历史隔离和无文本片段。容器暴露前后端端口，挂载目录保存仓库与向量数据。|

### 两个会改变产品设计的细节

**超长问题可能得到缺少证据的回答。** [重试逻辑](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/api/services/research.py#L260-L310)捕获模型长度限制错误后，会用精简提示词再次请求。[精简分支](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/api/chat/_prompts.py#L19-L31)用一段说明替换检索上下文。此时仍有回答，不代表模型看到了刚才检索到的代码。我的设计会保留已找到的原文，提示缩小范围，暂停给出适用性结论。

**定位到一行，不代表整段都存在。** [定位函数](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/api/services/codemap.py#L174-L195)先做完整字符串匹配，失败后改搜第一条非空行，并按片段长度推算结束行。我从固定版本单独提取 `_locate_snippet`，用下面四行模拟两个调用位置，实测了三次。

```python
check(x)
run_a()
check(x)
run_b()
```

|要定位的片段（斜杠表示换行）|实际返回|查原文后的判断|
|---|---|---|
|check(x) / run_b()|第 3–4 行|两行完全一致|
|check(x) / run_c()|第 1–2 行|仅首行一致，文件中没有 run_c()|
|unknown()|None|未找到|

复现时在该版本的 `api/services/codemap.py` 中单独复制第 174–195 行函数，把上面四行作为第一个参数，表中片段作为第二个参数，行间使用换行符。行号从 1 开始。这个实验只检查定位函数，没有启动服务或调用大模型，不能用它估计真实回答的错误率。

项目有[中文编码引用测试](https://github.com/AsyncFuncAI/deepwiki-open/blob/dacfbed4ae4bcae2ef008fcf85770ab23197aa1d/tests/backend/services/test_codemap.py#L17-L46)和上述回归测试。在核对的 README 与测试中，未找到与本项目同口径的前三条函数命中率、硬件适用性误判率或工程师节时数据。

## 四、回到自己的项目

|设计选择|原因|落到[项目目标](02-business.md)里的变化|
|---|---|---|
|保留按文件分组的结果，补上固定版本和函数名|同一个函数可能在两个分支有不同的输入限制|V0 对照版本、路径和函数验收，不能只看名称|
|引用回查采用完整匹配|上面的第二个样例说明首行相同会造成误导|V0 用原文核对全部引用。重复匹配时加函数范围，仍有歧义就只显示文件线索|
|保留检索和生成分开的结构|需要区分“没搜到”和“搜到了但解释错了”|V1 分别记录候选、证据和回答，增加超长输入、检索失败和撤权测试|
|暂缓整库 Wiki 和多轮导览|工程师有明确任务时，先看候选和调用示例就能开始核对|V2 观察正确判断用时及主动复用，暂不统计生成页数|

读源码后，我仍然选择从查找候选函数切入。改变的是“找到”的标准。工程师点开结果，需要在指定版本中看到与说明一致的代码，才能把它当成下一步试接的依据。
