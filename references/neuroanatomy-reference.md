# 002｜神经科学科研绘图解剖参考库（Anatomy Grounding Library）

> **版本**：V1.0｜2026-10-26｜独立资源库 / 与 `001_公众号文稿.md` 联动  
> **用途**：为公众号固定模板的 `image2` 提示词、神经调控机制图、DBS/EES/SCS/VNS/BCI、人体肢体与步态示意提供**可核查的解剖依据、数据参考、专业来源及审图规范**。  
> **启动要求**：用户每次说“固定模板输出”，先**实际读取 `001_公众号文稿.md` 全文**，再**实际读取本文件全文**；若需要绘制人体/动物、脑、脊髓、外周神经、植入设备或动作姿态，执行本文件的「参考图谱选择 → 解剖锚定卡 → 图前事实核查 → 提示词内联约束 → 科学审图」。不得凭记忆跳过。  
> **性质**：专业资料索引 + 依据文献提取的**一般性解剖关系**，不是患者个体影像、无创/有创手术规划材料，也不是自动授权复制的素材库。**真实患者影像、原文图和器械型号总是优先于一般图谱；若二者冲突，必须排查物种、坐标系、解剖变异与论文语境。**  
> **核验日期**：2026-10-26。外部网址及许可可能更新，正式使用或转载前应重新检查。

---

## 0｜给其他提示词/工作流调用的强制指令（直接复制）

```text
ANATOMY GROUNDING — REQUIRED BEFORE IMAGE2 PROMPTS
1) Read the FULL current editions of 001_公众号文稿.md and neuroanatomy-reference.md. Do not use memory as a substitute.
2) Extract all anatomy-/implant-/movement-sensitive statements from the source paper, including main figures, captions, methods and device model numbers.
3) Select primary anatomical references by SPECIES, AGE, STRUCTURE, VIEW and COORDINATE SPACE; consult at least two complementary sources for complex deep-brain targets, spine-root relations or joint/limb geometry. The original study's patient-specific data take precedence.
4) Produce one unique Anatomy Grounding Card per figure: scientific question, dominant visual, species, projection, 3–6 landmarks, topology, laterality, device geometry, verified numbers, acceptable simplification, forbidden errors, source IDs and uncertainty.
5) Embed concise, figure-specific anatomy and geometry constraints in EVERY English image prompt. The external image generator may not be able to open this local markdown or visit links; therefore DO NOT merely say “refer to anatomy library.” Supply the relevant verified facts in the prompt itself, and provide actual reference pictures only when they are available and permitted.
6) Reject drawings with wrong anatomy, laterality, vertebral-versus-spinal-segment confusion, incorrect surgical-device layers, impossible biomechanics or invented data. If reliable anatomy for a requested detail is unavailable, simplify/omit it and flag the uncertainty. Never invent MNI coordinates, fiber-tract endpoints or patient-specific positions.
7) Respect source licensing; attribution and use permissions are assessed separately from scientific accuracy.
```

**技术边界**：本 MD 里有链接和图谱描述，**并不等于已经把图谱图像作为模型输入**。若工具可联网，先访问专业图谱并查看实际切面；若图片生成工具不能打开网页，写提示词的模型需要把核查过的关键关系**内联写入英文提示词**，并在实际允许的情况下附上参考图。对于复杂解剖，单靠文字仍可能失败；因此成图后必须逐区核对，必要时用真实MRI/3D图谱渲染为底稿进行人工重绘，而不是无限重复生成。

## 1｜来源优先级与选材规则

| 级别 | 参考来源 | 可靠用途 | 不能做什么 |
|---|---|---|---|
| **P0（项目真值）** | 本篇论文原始影像/手术重建/图注/补充方法/刺激电极型号与术式；有条件时患者个体MRI/CT | 本研究的电极数量、靶点、方位、左右侧、病例姿态、真实技术流程 | 把特定患者的电极坐标机械套用其他病例；从示意图推断未报道的数据 |
| **P1（结构真值）** | Allen、Jülich、CIT168、DISTAL、SUIT、Waxholm、经同行评议的MR解剖文章 | 正常解剖、立体空间位置、物种/参考空间、核团相对关系 | 无条件代替个体影像；直接把atlas probability当确定边界 |
| **P2（生物力学真值）** | ISB关节坐标规范、OpenSim模型、同行评议的步态研究、ASIA/ISNCSCI | 人体姿态、肢体关节活动、步态事件、节段性神经学术语 | 把正常步态参数直接赋给偏瘫/SCI/PD患者 |
| **P3（器械真值）** | 厂商IFU、官方器械技术资料、论文手术方法、监管机构公开器械说明 | 导线接点数量/排列、电极位置、植入路径、刺激类型 | 将某一型号参数直接推广到所有厂家产品 |
| **P4（仅风格参考）** | 常见BioRender风格示例、商业素材、搜索引擎图片 | 留白、层级、配色的审美参考 | 作为解剖定位、设备尺寸、真实影像的唯一证据 |

**检索次序**：核对论文主图/图注 → 查 `§2` 图谱目录 → 查 `§3–§7` 解剖表和设备约束 → 浏览真实切面或可许可的参考图 → 形成 `§8` 单图卡 → 写英文image2提示词 → `§10` 逐图审查。若有两种相反位置关系，不通过「猜测」解决：先明确是**人还是小鼠/大鼠、左/右、冠状/轴位/矢状、影像学左右规则、MNI还是个体空间**。

---

## 2｜专业图谱和公开数据入口（带真实数据规格）

### 2.1 人脑皮层与标准空间

| 编码 | 专业资源与直接链接 | 核实的数据/定位优势 | 适用对象/局限 |
|---|---|---|---|
| **B01** | [Allen Brain Map — Anatomy](https://brain-map.org/atlases/anatomy)；[Allen Human Brain Reference Atlas](https://brain-map.org/support/documentation/allen-human-brain-reference-atlas)；[Atlas Viewer](https://atlas.brain-map.org/) | 成人参考图谱含 **106幅冠状Nissl标注切面**，间距约 **0.4–3.4 mm**；分脑回和modified Brodmann标注，适合核查中央沟、额顶叶、皮层位置。Allen另有基于**152个年轻成人**标准模板的HMBA、500 μm体素尺度的重采样版本，属于不同数据产品，不能与上述单例组织学冠状图混为一谈。 | 成人皮层、M1/S1、脑叶外形；不同数据集的坐标和分辨率需逐一识别。 |
| **B02** | [Jülich Brain Atlas](https://julich-brain-atlas.de/atlas) | 3D**概率性细胞构筑图谱**，连接BigBrain高分辨组织学和受体/纤维数据；BigBrain参考组织学体素约 **20 μm**。 | 皮层亚区、丘脑及复杂组织学背景；20 μm不等于患者MRI分辨率，不可直接作为手术靶点精度。 |
| **B03** | [Allen Interactive Atlas Viewer](https://atlas.brain-map.org/)；[说明](https://atlas.brain-map.org/atlas/about) | 逐切面定位、结构树和组织学观察；适合作为实际图谱浏览的第一个入口。 | 图片使用需查看**Allen Citation Policy / Terms of Use**；可看不意味着可不署名复制。 |
| **B04** | [人脑皮层功能解剖：NCBI](https://www.ncbi.nlm.nih.gov/books/NBK575742/)；[中央前回专题](https://www.ncbi.nlm.nih.gov/books/NBK544218/) | **M1/BA4位于中央沟前侧**；下肢足部运动表征偏**半球内侧、旁中央小叶前部**，手/上肢表征相对偏外侧。 | 绘制SEEG/BCI皮层足区、上肢康复。运动人形图是概略组织，不应画成边界清晰的固定地图。 |

### 2.2 脑深部核团、DBS和小脑齿状核

| 编码 | 专业资源与链接 | 核实的硬信息 | 注意事项 |
|---|---|---|---|
| **B05** | [CIT168 亚皮层高分辨率概率图谱（全文）](https://pmc.ncbi.nlm.nih.gov/articles/PMC5903366/)；[PubMed](https://pubmed.ncbi.nlm.nih.gov/29664465/) | 基于高分辨T1w/T2w群体模板，**700 μm各向同性**，可辨认STN、SNr/SNc、红核、纹状体等边界；Figure 1有核团切面。 | 概率边界并非患者确定边界；STN/SN相邻易重叠，需按轴位/冠状位核验。 |
| **B06** | [DISTAL atlas / Ewert et al., NeuroImage 2018](https://pubmed.ncbi.nlm.nih.gov/28536045/)；[DOI](https://doi.org/10.1016/j.neuroimage.2017.05.015) | 综合MRI、组织学与结构连接的**DBS亚皮层图谱**，含STN、GPi及相关功能亚区，适合建立术式示意。 | 亚区由图谱或连接推断，**不能画成每个人肉眼可见的绝对界线**。 |
| **B07** | [Lead-DBS 资源](https://www.lead-dbs.org/download-lead-dbs/)；[相关方法论文](https://doi.org/10.1016/j.neuroimage.2018.08.068) | 术后导线重建、群体标准空间、电极接触点与核团关系、VTA/E-field近似展示的常用工具。 | 软件明确非临床诊断用途。**VTA是模型近似**，不能涂满半个脑、不能把刺激场画成单根神经纤维。 |
| **B08** | [MR脑深部核团解剖综述](https://pmc.ncbi.nlm.nih.gov/articles/PMC4202840/)；[STN/SN专门MR综述](https://pubmed.ncbi.nlm.nih.gov/19959016/) | **STN典型位于SN的上方/偏外侧**，红核外侧、内囊内侧；常见T2低信号。 | 视图差异明显；不能将“STN上方”画成远距离相隔的两个独立豆状结构。 |
| **B09** | [SUIT小脑/脑干模板](https://diedrichsenlab.org/imaging/suit.htm)；[小脑图谱集合](https://diedrichsenlab.org/imaging/atlasPackage.htm)；[Diedrichsen et al. 2011](https://pubmed.ncbi.nlm.nih.gov/20965257/) | SUIT关注小脑与脑干精确配准；深部小脑核团可参照**概率图谱**；2009叶区图谱基于20名健康成人，小脑深核图谱见2011论文。 | 小脑齿状核不是丘脑齿状核；若引用SUIT可下载素材，部分数据标**CC BY-NC 3.0**，商业公众号图片的再利用需核实许可。 |
| **B10** | [齿状核解剖综述](https://www.ncbi.nlm.nih.gov/books/NBK554381/)；[齿状核与小脑上脚纤维解剖](https://pubmed.ncbi.nlm.nih.gov/34062299/) | 齿状核（DN）是**小脑深核中最外侧、体积较大**的核团，位于**小脑白质内部**；输出与小脑上脚相关，部分通路经交叉到对侧丘脑/皮层。 | 不应把DN画在大脑半球内、脑桥内或小脑皮质表面；交叉与同侧/对侧需以具体束路文献为准。 |
| **B11** | [FreeSurfer thalamic nuclei atlas](https://surfer.nmr.mgh.harvard.edu/fswiki/ThalamicNuclei)；[相关概率性丘脑分核研究](https://doi.org/10.1016/j.neuroimage.2018.08.012) | 通过组织学及MRI结合给出丘脑核团概率定位参考，适用于VIM/CM等**丘脑内部靶区的相对示意**。 | 丘脑小核团在常规MRI不一定直接可分辨；CM（中央中核）与VIM不是同一靶点。 |

**脑深部靶点的三源最低标准**：① 本篇论文患者MRI/术后CT/手术图；② B05/B06/B08/B09/B11里至少一种**空间或组织学图谱**；③ B07或原文设备资料**核查导线与VTA**。若没有足够证据，退回到简洁的剖面/轮廓示意，明确 `schematic, not to scale`，不绘制精确手术坐标。

### 2.3 小鼠/大鼠脑图谱（禁止跨物种复用）

| 编码 | 图谱及直接链接 | 可核查数据 | 使用约束 |
|---|---|---|---|
| **A01** | [Allen Mouse CCFv3/CCF 2020 数据说明](https://alleninstitute.github.io/abc_atlas_access/descriptions/Allen-CCF-2020.html)；[在线图谱](https://atlas.brain-map.org/) | 基于**1,675只成年C57BL/6J小鼠**序列双光子断层成像，**10 μm体素**；分有43个新皮质区（含层）、314个皮质下灰质结构、81条纤维束与8个脑室结构。 | 小鼠脑型不能当成人脑；冠状/矢状方位、坐标和脑区命名以CCF版本为准。 |
| **A02** | [Waxholm Space Sprague–Dawley大鼠图谱（Nature Methods 2023）](https://www.nature.com/articles/s41592-023-02034-3)；[EBRAINS入口](https://ebrains.eu/data-tools-services/brain-atlases/rat-brain)；[NITRC数据集](https://www.nitrc.org/projects/whs-sd-atlas/) | 开放的SD大鼠脑MRI/DTI图谱；原始结构MRI约**39 μm**、DTI约**78 μm**；v4含**222个脑区标注**（部分更新v4.01为224）。公开NIfTI体积、label文件；含bregma/lambda定位。 | 如果实验为Wistar/其他品系或幼年动物，须注明变异；不可直接用人体STN或小鼠CCF坐标代替。 |
| **A03** | [Waxholm 2014原始方法论文](https://pmc.ncbi.nlm.nih.gov/articles/PMC4160085/) | 39 μm T2/T2*与78 μm DTI，原始切面/标注和坐标系统定义。 | 版本4的222结构数以A02新资料为准，不把旧版76结构误作最新版。 |

**动物科研制图**必须先写 `species / strain / age / hemisphere / anatomical plane / atlas & version`。小鼠`M1/M2/VM/PF/SNr`等定位先用对应物种结构名称；不能将大鼠的腹内侧丘脑（VM）图谱边界照搬到小鼠或人。

### 2.4 脊髓、脊神经根和EES结构参考

| 编码 | 来源与链接 | 已核实的解剖数据与作用 | 局限 |
|---|---|---|---|
| **S01** | [NCBI：Spinal Cord Morphology](https://www.ncbi.nlm.nih.gov/books/NBK545206/) | 成人脊髓从延髓向下，**脊髓圆锥常在L1–L2椎体水平**；共有31个脊髓节段/31对脊神经；颈8、胸12、腰5、骶5、尾1。 | 个体存在圆锥变异，绝不能机械地把图谱一格一格与椎体对应。 |
| **S02** | [NCBI：Physiology, Spinal Cord](https://www.ncbi.nlm.nih.gov/books/NBK544267/)；[Spinal Nerves](https://www.ncbi.nlm.nih.gov/books/NBK542218/) | 灰质位于中央呈H/蝶形，周围白质；后根主要传入感觉，前根主要传出运动，后根神经节位于脊神经根外周部分。**椎管内尾侧为马尾神经根**。 | 后根神经节和后根入髓区不是同一位置。 |
| **S03** | [Rowald et al., Nature Medicine 2022](https://www.nature.com/articles/s41591-021-01663-5) | SCI步态EES关注**腰骶段背根/背根入髓区域的募集**；刺激桨状导线位于**硬膜外**，电流对传入纤维的募集与电极-神经根相对几何关系有关。 | 不同EES系统的接点数/导线形状不同，不能默认所有都是16/32触点。 |
| **S04** | [2026版ISNCSCI官方入口](https://asia-spinalinjury.org/isncsci-resources/)；[2019修订全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC8152171/) | 官方**AIS A–E**、神经损伤平面、感觉/运动保存等术语和检查标准。2026已有**第9版**信息。 | 官方手册和评分图版权受限；不能未经授权复制ASIA原始图表。**AIS B≠无所有感觉、≠解剖完全横断**。 |

### 2.5 人体、肌肉、关节、步态与动作

| 编码 | 来源与链接 | 可用事实/数据 | 注释 |
|---|---|---|---|
| **M01** | [ISB：踝、髋、脊柱坐标系](https://pubmed.ncbi.nlm.nih.gov/11934426/)；[ISB：肩、肘、腕、手坐标系](https://pubmed.ncbi.nlm.nih.gov/15844264/) | 关节解剖坐标、旋转轴定义、角度表达顺序的规范性论文。 | 是**定义和测量标准**，不是固定“每个人应该多少度”的姿态参数表。 |
| **M02** | [OpenSim上肢模型（官方）](https://opensimconfluence.atlassian.net/wiki/spaces/OpenSim24/pages/54002482) | 可见肩肘腕肌骨模型的多个视角、肌肉走行与关节旋转；适合辅助建立**可行的上肢动作**。 | 肌骨模型为模型化近似，需结合目标患者和论文姿势，不是照片真值。 |
| **M03** | [正常与卒中步态综述](https://pmc.ncbi.nlm.nih.gov/articles/PMC8217618/)；[步态异常临床综述](https://link.springer.com/article/10.1007/s00508-016-1096-4) | **健康成人舒适步行**的一般示意：站立/支撑相约**60%**、摆动相约**40%**；前/后两次双支撑；初始接触—负重反应—中期支撑—末期支撑—预摆动—初摆动—中摆动—末摆动。 | 约数只用于正常步态教学示意；PD冻结步态、卒中偏瘫、减重支撑/助行器下的比例会改变。 |
| **M04** | [步行生物力学研究](https://pmc.ncbi.nlm.nih.gov/articles/PMC2894890/) | 常规步态周期从同侧足跟首次着地到下次同侧足跟着地，摆动相该足离地，支撑相该足着地；正常步行含双脚着地的双支撑阶段。 | 步态图的接触点与支撑力必须物理一致。 |

### 2.6 颈部迷走神经、VNS与真实人体3D解剖辅助

| 编码 | 专业资源与链接 | 本库确认的解剖数据 | 绘图警示 |
|---|---|---|---|
| **V01** | [NCBI：颈动脉鞘解剖](https://www.ncbi.nlm.nih.gov/books/NBK519577/) | 颈部迷走神经（CN X）沿**颈动脉鞘**向下行，通常处于颈动脉与颈内静脉**后方及两者之间附近**，深于胸锁乳突肌区域。 | 颈部VNS线圈必须环绕**迷走神经本身**，不是缠住颈总动脉/颈内静脉/交感干。 |
| **V02** | [尸体解剖：Positional Relations of the Cervical Vagus Nerve Revisited](https://pubmed.ncbi.nlm.nih.gov/28145065/) | 在**35具尸体C3–C6水平**检查中，文献识别到**18种解剖排列**；“经典的颈动脉与颈内静脉间偏后内侧定位”仅在约**42%**观察中存在。 | 非患者影像的示意图可画**常见走行**，但不得把经典示意当作所有患者的确定位置。 |
| **M05** | [Open Anatomy Atlas 在线浏览器](https://cognitionlabsnuc.github.io/open-anatomy-atlas/)；[开源代码与数据集说明](https://github.com/CognitionLabSNUC/open-anatomy-atlas) | 可旋转的人体3D层次参考；可切换 BodyParts3D / Z-Anatomy，查看主要骨骼、肌肉、韧带、脑区和结构名。 | 这是**辅助可视化，不是所有精细结构的医学金标准**；项目软件开源不代表每种底层模型都许可直接商用，需要逐条核验许可。 |

**VNS专用核查**：先由原文确认左/右颈迷走神经、颈部电极个数及形态、体内/体外脉冲发生器位置、导线皮下走行，以及**定时开环、响应性/闭环或运动配对触发**的真实类型；再以V01/V02观察真实颈动脉鞘局部结构。出现典型位置即可，但不要求每例均是同一血管横断面排布。人体外观与肌肉层次可用M05辅助检查。

### 2.7 真实植入器件规范（仅作**具体型号**案例）

| 编码 | 来源 | 可核实信息 | 防错规则 |
|---|---|---|---|
| **D01** | [Medtronic 3389 规格的同行评议模型论文](https://pmc.ncbi.nlm.nih.gov/articles/PMC3233722/) | **Model 3389**为**直径1.27 mm、4个环形接点、单接点长1.5 mm、接点间隙0.5 mm**。 | **只对3389成立**。不得给方向性电极画4个完整圆环，反之亦然。 |
| **D02** | [FDA DBS导线设计比较公开技术说明](https://www.accessdata.fda.gov/cdrh_docs/pdf15/P150031S028B.pdf) | 方向性与非方向性DBS接点几何不同，不同品牌可有8接点/分段接点设计。 | FDA文档里的表格/产品照片不等于可任意转载。 |
| **D03** | [Lead-DBS官方](https://www.lead-dbs.org/download-lead-dbs/) | 可在患者影像与特定导线模型基础上评估导线中心、活性接点、空间归一化和近似刺激场。 | **电场分布≠真实神经激活的直接成像**；刺激场不得画成确定的边界或指定未知电场强度。 |
| **D04** | [Nature Medicine EES论文](https://www.nature.com/articles/s41591-021-01663-5) + 本篇论文Methods | 桨状EES通常放置硬膜外侧、靠近脊髓背侧及目标背根/入髓区；具体导线型号、接点数与节段需据原文确认。 | **切勿把EES画进脊髓实质、椎体骨皮质或者脑脊液中央腔。** |

---

## 3｜关键脑解剖位置及纤维束关系（逐项可用于image2）

### 3.1 人体大脑与运动皮层

| 结构 | 正确位置/关系 | 优先视角 | 错误红线 | 来源 |
|---|---|---|---|---|
| **M1 / BA4** | 位于额叶**中央前回及其内侧延续**，中央沟**前方**；运动输出偏对侧。 | 顶视/内侧矢状、侧面示意 + 中央沟轮廓 | 画到中央沟后方S1或颞叶；把M1当成球状深核。 | B01,B04 |
| **M1下肢足区** | 主要偏向**半球内侧旁中央小叶**；两侧腿区在大脑纵裂两侧彼此邻近。 | **内侧面或冠状位贴近纵裂**；必要时顶视透明皮层 | 在外侧裂旁/颞叶上画双足运动区；两侧深电极穿过对侧半球。 | B04 |
| **M1上肢/手区** | 相对下肢区更外侧，位于中央前回沿皮层延伸区域。 | 外侧面、中央沟局部放大 | 和内侧下肢区混用；画出不存在的独立“腕部核团”。 | B04 |
| **皮质脊髓束CST** | 运动皮层及其他额顶叶来源→放射冠/内囊后肢→大脑脚→脑桥腹侧→延髓锥体，多数在**锥体交叉**转对侧后入脊髓侧索。 | 连续冠状+脑干矢状插图 | 在丘脑核心直通肌肉；漏画脑干并声称未交叉、两侧完全等同。 | [CST综述](https://www.ncbi.nlm.nih.gov/books/NBK535423/) |
| **初级体感皮层S1** | 中央沟后方的中央后回。 | 大脑侧面或冠状 | 与中央前回位置互换。 | B01,B04 |
| **额叶—丘脑—基底节网络** | 皮层、丘脑、纹状体、GPi/GPe、STN、SN分处不同解剖层次，神经纤维有不同方向。 | 冠状/轴位 + 简化网络；勿混成同一层画面 | 将STN/SN画在大脑外侧表面或与小脑齿状核相邻。 | B05,B06,B08 |

### 3.2 深部靶点（最重要的几组）

| 结构 | 典型相对关系（不是个体手术坐标） | 画法与来源 | 绝对避免 |
|---|---|---|---|
| **STN：丘脑底核** | 位于丘脑腹侧/间脑—中脑交界，**SN上方并常偏外侧**，红核外侧、内囊内侧附近；小、斜置杏仁样核团。 | T2/SWI轴位或冠状局部，严格依据实际切面；B05,B06,B08。 | 随意定MNI坐标；画到丘脑正中；与SN相隔几个厘米；画成圆球。 |
| **SNr：黑质网状部** | 属于中脑**黑质**的一部分，典型位于较**腹侧**，与SNc邻接、总体在STN下方；实际边界随层面变化。 | 引用CIT168 SNr/SNc分区切面；B05,B08。 | SNr当作SNc；与STN画成同核；画在小脑。 |
| **SNc：黑质致密部** | 多巴胺细胞较丰富，典型相对SNr更**背侧**；与SNr并非纯粹平行且无交错的理想线条。 | 冠状/轴位细部；B05、专业MRI综述。 | 强加笔直、完全隔离的分界或由一个接触点推定完全只激活SNr。 |
| **VIM：丘脑腹中间核** | 丘脑腹侧**运动相关核团**；靠近丘脑内其他核团，通常不能把常规MRI轮廓视为精确可见。 | 丘脑局部影像+概率边界；B11,B06。 | 把VIM画成STN/红核，或与CM混名。 |
| **CM：丘脑中央中核** | 属**丘脑板内核群**；与VIM、丘脑旁束核（PF）及STN在空间与功能上不同。 | 丘脑冠状/轴位细部 + 参考丘脑分核图；B11。 | 因“中央中核”字面含“中心”就画到第三脑室内。 |
| **DN：小脑齿状核** | 位于**左右小脑半球内部白质**，小脑深核中较外侧；输出沿小脑上脚及其相关路径。 | 小脑冠状/轴位局部，突出齿状/波齿轮廓；B09,B10。 | 画在丘脑/脑桥或小脑皮质表面；以示意图推定精确分区。 |
| **红核 RN** | 中脑被盖内，用于STN/SN定位的可靠参照之一。 | 中脑轴位或冠状；B05,B08。 | 和SN/STN同色并误标。 |

**DBS轴位/冠状图强制备注**：注明 **radiological convention/neurological convention** 以及患者左/右；如果未核对，干脆省略带侧别的坐标和箭头。若描绘真实靶点患者，要核对植入路径、活性接点以及是**单侧还是双侧**、**环形还是方向性**、刺激相关区是患者级还是组级统计。**VTA是计算预测，不能误标为术中实测体积。**

### 3.3 脑干、小脑输出与交叉

- **正常脑干纵向顺序**：中脑（superior）→脑桥→延髓（inferior）→脊髓。小脑位于脑干**后方**。不要画成脑桥在小脑后方或延髓连接额叶。
- **DN-DRTT/齿状核—红核—丘脑联系**：需要小脑上脚、其交叉以及向丘脑/皮质的延伸；详细起止点和交叉情形受具体纤维束定义与追踪方法影响，**不同论文中的DRTT分支不能无条件合并**。优先查看原文tractography + B09/B10；不要凭想象画一条完全直线连接DN与M1。
- **CST多数纤维于延髓锥体交叉**，参考范围**约75–90%**（文献综述范围），该数字只用于概念校准，不必写在成图；[原始来源](https://www.ncbi.nlm.nih.gov/books/NBK535423/)。
- **神经束解剖 ≠ DTI确定性**：DTI估计的是水扩散方向，三维束追踪只是结构推断；不要把束追踪图解读成证明某条细胞级轴突实际发生了再生。

---

## 4｜脊髓与脊柱解剖的逐项数据（重点纠错）

### 4.1 脊髓节段 ≠ 椎体水平

| 项目 | 推荐正确表达 | 为什么不能乱画 | 来源 |
|---|---|---|---|
| **脊髓终点** | 成人脊髓圆锥通常终止在**L1–L2椎体水平附近**，其下为马尾神经根。 | 不能把实体脊髓画到L5或骶骨底部。 | S01,S02 |
| **神经数量** | **31对脊神经**：C8、T12、L5、S5、Co1（合计31），但**颈椎仅7块**。 | C8神经不代表有C8颈椎。 | S01,S02 |
| **脊髓分节** | L1–S2可指**脊髓神经节段或相应神经根**，不等于同名**椎体的实际所在水平**。 | 脊髓相对椎柱生长长度不同，低位脊髓节段通常位于更高的椎体水平。 | S01–S03 |
| **灰质/白质** | 横断面中央蝶形灰质，外周白质；后角/后根输入感觉信号，前角/前根涉及运动输出。 | 画成空心大管、所有神经从同一前侧出口出入、前后极性倒转。 | S02 |
| **脊膜层次** | 脊髓表面软膜 → 含脑脊液的蛛网膜下腔 → 蛛网膜/硬膜 → **硬膜外空间** → 椎管骨性边界。 | EES/SCS硬膜外导线不应漂浮在脑脊液里，更不应刺穿脊髓实质。 | S02,S03 |
| **神经根关系** | **后根传入**（带背根神经节），**前根传出**，合并为混合脊神经后再分支；具体走行随节段变化。 | 不应把后根神经节放在脊髓实质内或把背根标成纯运动根。 | S02 |

### 4.2 EES/SCS局部切面的必画结构

1. **从外到内**：椎弓/椎管轮廓 → 硬膜外脂肪/空间 → **硬膜囊** → 脑脊液/蛛网膜下腔 → 软膜与脊髓；画**背侧**植入式EES桨状电极时，位置应在脊髓**后方、硬膜外**，不是脊髓内部。图允许简化具体膜层，但不能颠倒顺序。
2. **脊神经根**：若主题为SCI EES，重点说明电极对**腰骶段背根/背根入髓区域**的募集，不要默认它直接刺激前角运动神经元或皮质脊髓束。
3. **术语分离**：`vertebral level`（椎体水平），`spinal cord segment`（脊髓节段），`spinal nerve root`（脊神经根），`dorsal root entry zone`（后根入髓区）；图注只允许在核对原文后使用。
4. **损伤水平**：SCI红色损伤灶位置必须对应原文伤段，若是AIS B则可有感觉保留；不能将AIS B画成完全断离成两截。
5. **导线与脉冲发生器**：核对为`paddle`还是`percutaneous cylindrical lead`、接点数量、导线走行、IPG是体内还是体外；禁止通用替换。

### 4.3 脑—脊髓接口BSI特例（第124期验证过的原文要点）

以 Jiang et al., *Med*, DOI **10.1016/j.medj.2026.101334** 为**特定论文实例**，**不要作为所有BSI研究默认设计**：

- 患者：**3名AIS B运动完全性SCI**患者，有部分感觉功能保留；**不是AIS A**，也不是“脊髓解剖完全断裂”。
- 皮层：双侧**M1下肢区**，**每侧1根SEEG深部电极**；每根10个接点，两个接点用于参考/接地，故每人**18个有效记录通道**；没有成百上千皮层表面网格，更不是全植入无线脑机。
- 脊髓侧：**16触点硬膜外桨状电极**，以目标**L1–S2腰骶神经根**为定位依据。注意**目标神经根/脊髓节段 ≠ 椎体L1–S2逐节植入**。
- 控制链：`M1运动意图 → SEEG记录 → Morlet时频 + CNN/LSTM解码 → 左髋屈/右髋屈/静息三分类 → 对应EES程控 → 神经根/脊髓网络 → 肌肉活动 → 辅助步行`；**静息在步行任务中对应双侧膝伸支持**，而不是所有情形下完全无刺激。
- 运动：术后第1天脑控下肢运动、2周内**减重支持下辅助步行**；不能画成无辅助自由行走。
- 限制：皮层**SEEG为临时电极**，3例分别术后**16/21/22天取出**；脊髓EES后续可保留，不能在画面上宣称“长期完全植入式无线BSI已获得验证”。
- 结论：即刻动作属于**人工旁路的功能替代**；2–3周训练中皮层功能连接、刺激阈值、肌体积变化仅提示伴随适应，**不能直接归因于自体神经再生或特异性BSI康复疗效**。
- 图像依据：原文**Figure 1–6及STAR Methods**。涉及实际病例，原文胜过所有通用图谱。

---

## 5｜肢体、步态和肌肉的几何/运动规则

### 5.1 人体比例与运动轴

- **不要强行使用一个成人“标准身高”“大腿/小腿固定厘米数”**。肌骨长短、体型、年龄和康复姿态不同。人物全身图以同一人的**肩宽、骨盆宽、大腿/小腿长度、前臂/上臂长度**保持一致为优先；同一人物多帧不能改变肢体比例。
- **肘关节**主导前臂屈伸，**腕关节**不是肘关节，屈腕与前臂旋前的旋转轴不同。画手部精细动作时，拇指为**2节指骨**，其余四指通常每指**3节指骨**；抓握姿势须有真实的掌指和指间关节屈曲。
- **肩关节运动**伴随肩胛骨运动，不可把上臂直接铰接在颈部；上臂抬高时肱骨头仍应与肩胛盂保持相对合理的关节关系。
- **下肢**为髋—膝—踝串联系统。步行摆动相：摆动腿离地、髋屈和膝屈协同、踝有足尖避地的策略；支撑腿与足底/地面存在相应接触与负重。**膝关节不要反向折断**。
- **坐姿起立**必须体现骨盆由座面离开、足底支撑、重心向前/上转移；不能画“膝伸直了但臀部悬空且脚没接触地面”。
- **步态比例**仅在标注“健康成人一般行走示意”时可用约60%支撑/40%摆动；SCI减重支持、机器人辅助、Parkinson FOG、卒中偏瘫、脑性瘫痪等不能硬套该比例。M01–M04。

### 5.2 助行器和减重系统

| 器具 | 正确视觉关系 | 常见错误 |
|---|---|---|
| **walker助行架** | 双手应接触合适位置的握把，框架支撑于地面，四脚/轮等结构按研究实际型号绘制。 | 助行器穿过下肢、手握空气、架子只有两腿悬浮。 |
| **体重减重吊带 BWS** | 吊带围绕骨盆/躯干适当部位，由上部承重系统悬挂，脚步可在地面/跑台接触，需看原论文。 | 把“辅助步行”画成完全不带悬吊装置的独立行走。 |
| **AFO踝足矫形器** | 作用于足踝/小腿，固定结构符合具体类型；前后人物视图一致。 | 把AFO当膝关节支架或将矫形器放在手腕。 |
| **康复机械外骨骼** | 髋膝驱动关节轴线与人体关节相近，固定绑带合理。 | 设备铰链远离真实膝轴、膝后反曲、无物理动力源。 |

### 5.3 可选的动作验证数据模板

在生成人物步态图前提取以下字段（未提供则不填，不猜测）：

```yaml
species: adult human
view: right lateral | left lateral | front | 3/4 perspective
action: seated | standing | stance | pre-swing | swing | assisted gait
side: left | right | bilateral
hip: flexion/extension direction, qualitative unless measured
knee: flexion/extension direction, qualitative unless measured
ankle: plantarflexion/dorsiflexion direction, qualitative unless measured
foot_contact: left | right | both | neither (only if assisted suspension)
support_device: none | walker | BWS | AFO | exoskeleton
motion_evidence: article video/figure or M01–M04 reference
unreported_values: NEVER invent angles, speed, stride length or gait symmetry
```

---

## 6｜按科研图的主题选择图谱（实际执行路由）

| 如果论文出现…… | 必读原文 | 推荐至少2种参考 | image2画面优先方案 |
|---|---|---|---|
| **STN / SNr / SNc / PIGD DBS** | 原文MRI/CT/电极重建/术式/参数 | B05 + B08；辅以B06/D01、厂家型号 | **中脑高分辨MRI局部剖面为主**，真实核团尺度 + 单根贯穿STN-SN的轨迹；不得用玩具式核团球。 |
| **VIM / CM / thalamus DBS** | 靶点、植入路径和电极型 | B11 + B06；必要时B01 | **丘脑局部冠状或轴位**，严格区别不同核团，不把丘脑画成外侧皮层。 |
| **DN-DBS / DRTT / 小脑功能网络** | DN分区影像、导线、fMRI/DTI方法 | B09 + B10；必要时B05 | **小脑半球深部齿状核 + 小脑上脚**，真实解剖清楚；纤维束仅绘被证据支持的路径。 |
| **人脑BCI/SEEG/ECoG** | 电极类型、侧别、数量、皮层任务区 | B01 + B04；必要时B05 | **近中央沟内侧面/冠状剖面**；SEEG深部圆柱电极与ECoG皮质表面贴片区分。 |
| **动物VM/PF/SNr回路、逆行示踪** | 动物物种/品系、切面、病毒注射点 | A01（鼠）或A02（大鼠），二选一，不能跨用 | 对应物种冠状切面，注射点/阳性胞体/投射纤维使用不同记号。 |
| **SCI、EES、SCS、脑脊接口** | 损伤水平、EES类型、靶神经根、椎体/脊髓节段 | S01 + S02 + S03；如有人脑再加B04 | **椎柱和脊髓的矢状剖面 + 背侧硬膜外局部放大**，区分椎体与神经节段。 |
| **VNS/iVNS** | 电极绕行侧别、颈段神经、胸前IPG与导线路径 | 原文手术图 + V01 + V02 + 厂家官方IFU | 颈部迷走神经与颈动脉鞘关系明确，电极不穿过颈动脉；不要无依据画成闭环。 |
| **卒中上肢康复 / 运动学** | 原文任务、动作、运动侧别、评分 | M01 + M02 + B04 | **手部关节和上肢肌骨运动为主图**；皮层通路作小插图。 |
| **步态/FOG/起立行走/神经机器人** | 原文实际动作照片/步态视频/设备型号 | M01 + M03 + M04；需要全身肌骨参考时加M05 | **人体全身姿势主图**；脚底接触与器械支撑关系优先。 |
| **单纯抽象统计数据/计算算法** | 论文设计及数据 | 无需复杂解剖，仍应本次阅读全文并检查本库的简化规则 | 不要强塞人脑3D装饰；流程图或证据地图即可。 |

**最低查证数量**：复杂核团/植入器械/椎体节段混用风险时至少**两个不同属性的权威参考**（例如MRI图谱 + 原文手术重建），且**原文必须是第一个证据源**。注意：两个引用同一底层图谱的数据网站不能算两个独立的解剖证据。

---

## 7｜让五张 image2 图保持专业并真正不同的固定分工

- **横版1｜解剖机制主图**（2.35:1）：一个**60–70%面积**的真实解剖主视觉 + 一个不超过25%的局部剖面/机制插图；禁止多列同权海报。**不准出现顶部刊名、论文标题、Published、DOI、作者机构**。
- **横版2｜技术机制/设备空间关系主图**（2.35:1）：选择前一图未用的视角，例如首图正中矢状，次图采用冠状局部剖面；技术链条控制在3–5个必要步骤，不喧宾夺主；同样无顶部论文信息。
- **竖版1｜关键科学发现**（3:4）：顶部18–22%为严格3行刊名、短英文标题与核实过的Published日期；正文只讲**一个**核心发现，优先人/动物真实解剖。
- **竖版2｜对照、影像或机制深挖**（3:4）：选取另一种视觉逻辑，例如靶点局部放大、细胞层次或实验与对照的清晰并置；禁止用伪造数值图表填空。
- **竖版3｜临床边界与转化**（3:4）：展示实际患者辅助设备或可及的器件路线，与前四图的主视觉显著不同；明确小样本、观察性、预临床或仅短期的限制。

**禁止视觉套路**：发光脑 + 发光脊髓 + 几根弧线 + 一个人偶在所有五张图重复；生硬三等分海报；复杂“科技全息屏”；无功能的圆圈箭头；夸大微观到宏观单箭头因果；所有脑结构用半透明胶冻质感；画面中使用从论文截取的低清图直接拼贴。

---

## 8｜每张图必填的 Anatomy Grounding Card（可直接粘贴到 Word 提示词前）

```markdown
### Figure X — Anatomy Grounding Card
- Primary scientific question（唯一科学问题）:
- Visual job（机制解释/解剖定位/临床姿态/定量结果）:
- Species / sex-age if material / condition:
- Reference space and view（MNI/subject space；冠状/轴位/矢状/斜位）:
- Laterality rule（患者左/右；radiological/neurological convention）:
- Dominant anatomy (occupies 60–70% of the scientific image area):
- Critical landmarks（3–6个）:
- Relationships that must stay correct（前后/背腹/内外/上下）:
- Device type / exact model / contact count / surgical layer:
- Confirmed numbers (source text/fig/table):
- Allowed simplifications（可简化但不改变科学含义）:
- Hard prohibitions（至少5条具体的错误，而非空泛审美词）:
- Original paper figure/method reference:
- External sources with URLs/source IDs（至少1条，复杂解剖至少2条）:
- Licensing/use note:
- Unverified anatomy or values to omit:
- Final aspect ratio / title region rule:
```

### 示例：人脑 STN+SNr 联合 DBS

```text
Adult human, a high-resolution coronal T2 MRI-informed schematic through the subthalamic region. The STN is a compact oblique structure superolateral to the substantia nigra, lateral to the red nucleus and medial to the internal capsule. Differentiate SNr from SNc according to MRI/atlas; do not draw them as large spherical nuclei. Draw one anatomically plausible descending cylindrical DBS lead whose contacts may sample STN and the nigral region at different depths; if the source paper uses a non-directional lead, depict ring contacts only. Do not invent exact millimetric target coordinates, stimulation spread contours or arbitrary side labels. Clinical patient-specific localization overrides the atlas schematic. Source anchors: CIT168 (B05), DISTAL (B06), MR deep-nucleus review (B08), original paper lead reconstruction.
```

### 示例：脑脊接口 BSI

```text
Adult human sagittal spinal cutaway with true vertebra–cord–root relationships. The spinal cord tapers into the conus near adult vertebral levels L1–L2; cauda-equina roots descend caudally. Make clear that L1–S2 refers to lumbosacral neural targets, not a cord occupying every L1–S2 vertebra. Place the original study's 16-contact epidural paddle dorsal to the cord/dural sac region as described in its surgical methods, never intramedullary. For a separate brain inset, show one SEEG depth electrode in each hemisphere near the medial M1 lower-limb representation, with 18 valid recording channels overall, not surface ECoG grids. Show body-weight-supported assisted gait only. Source anchors: S01–S03, B04, Jiang et al. Med 2026 Figure 1–6 and STAR Methods.
```

---

## 9｜image2英文提示词的“引用本库”标准方式

以下文字应出现在每一个完整 image2 提示词的**单图设计信息或正文**，并由工作流补齐中括号内实际内容：

```text
ANATOMICAL GROUNDING (VERIFIED BEFORE RENDERING):
This illustration is anatomically grounded in the source paper's [figure and methods] and in [named public atlas/review, version, URL]. Use the [specified view] of [species], with accurate [3–6 landmarks and relative spatial relationships]. The implant is [exact type, contact geometry, location and laterality], not a generic replacement. Show [true action/clinical support]. Simplify only [explicitly safe parts]. Do not fabricate [coordinates, joint angles, stimulation metrics, clinical outcomes]. Reference links are documentation of the checked anatomy; do not imply they have been directly loaded into the image model unless actual reference images were attached.
```

**非常重要**：`neuroanatomy-reference.md`是**提示词作者应先读取的技术依据**；不是让图像生成器直接理解磁盘绝对路径的“魔法指令”。如果最终image2只能拿到一段纯文本，应把本图必需的锚点、方位、数值、禁止错误都写进去，不能只写“see file 002”。附图需要来源许可或使用用户已拥有版权的原文图片/自行生成的参考3D视图。

---

## 10｜最终强制 QA：解剖/植入/人物动作 20项硬检查

1. [ ] 本次实际重读了本库和 `001_公众号文稿.md`，核对版本。
2. [ ] 论文原始Figure/legend/Methods已查看；图中关键位置可逐条追溯。
3. [ ] 区分人/大鼠/小鼠及品系；没有跨物种脑形混用。
4. [ ] 已标注或自查左/右、内/外、背/腹、前/后；MRI左右显示约定不冲突。
5. [ ] 视图（冠状/轴位/矢状/3/4）明确，局部放大能匹配主图。
6. [ ] M1腿区/手区与中央沟及旁中央小叶关系正确。
7. [ ] STN/SNr/SNc/红核/丘脑相对位置、大小和边界没有互换。
8. [ ] 小脑齿状核在小脑**内部**，小脑—脑干排列正确。
9. [ ] CST/DRTT等纤维束的起点、终点、交叉与证据级别没有虚构。
10. [ ] 脊髓节段与**椎体水平**分开；圆锥/马尾没有误画。
11. [ ] 前/后根、背根神经节及硬膜外/蛛网膜下腔没有互换。
12. [ ] 脑电极明确是SEEG/ECoG/μECoG/Utah还是其他，数量与接点一致。
13. [ ] DBS直环/方向性、电极接点数/间距已与原文具体型号核对。
14. [ ] EES/SCS导线位于正确组织层面；未画入实质或血管。
15. [ ] VNS颈部与胸前IPG关系已按原文术式核对，闭环/定时类型不混。
16. [ ] 人体肩肘腕髋膝踝活动轴无反折，左右手足指趾数目正常。
17. [ ] 步态支撑、摆动、足底触地与重心符合本研究实际任务。
18. [ ] BWS/walker/AFO/exoskeleton有真实接触、受力与固定关系。
19. [ ] 没有伪造原文未给出的患者坐标、解剖毫米值、曲线、百分比或成效。
20. [ ] 五张图有不同的主视觉和视角，不只是五种排版的相同海报；版权许可与署名已检查。

**失败处理**：若第3–18条任一失败，不是轻微风格问题，须**修改解剖和设备设计并重新生成/重绘**；如果生成器连续失败，改用真实图谱/官方公开MRI与可许可的3D重建作参照制作人工矢量图，或**减小解剖细节**，不能继续用漂亮但错误的器官替代。

---

## 11｜如何实际获取图谱数据 / 参考视图

**优选方法（不假定所有资源能下载）：**

1. **标准人脑皮层**：打开B01/B03，检索对应脑叶、皮层区和切面；截图用于**内部核查**时保留来源及侧别；正式复用需核实使用条款。对于基于MNI空间的模型，可使用B01 HMBA以及B02的组织学对照；记下分辨率与坐标空间。
2. **深部核团**：使用B05 CIT168公开图像或B06 DISTAL等atlas数据在3D Slicer / ITK-SNAP / FSLeyes中检查**相同层面**。需STN/SNr/SNc同时出现时优先CIT168并核对B08的临床MRI影像；如发生图谱—患者不一致，患者重建优先。
3. **小脑**：B09 SUIT提供图谱和MRI归一化参考；在观察DN形态后重新绘制简约插图，勿直接提取有许可限制的图像商用。
4. **大鼠/小鼠**：A01鼠CCF、A02大鼠WHS-NITRC都有3D体积或切面；必须记下`atlas version`、体素大小、bregma坐标体系以及脑区名称。
5. **脊髓**：用S01/S02验证纵向圆锥、神经根、前后根及膜层；S03验证EES桨状接点与背根关系，原文手术影像锁定患者特异性位置。
6. **肢体**：用M01确定运动轴，用M02 OpenSim 3D上肢肌骨视图核查可行姿态，用M03/M04核实步态事件；必要时自行用骨架/运动学简图验证关节和接触点后再做艺术化绘图。
7. **设备**：用原文Figure、Methods和具体型号官方资料核对接点排列。若不知道型号就**不画放大到可数接点的特写**。

**版权分离**：开源软件 ≠ 图谱图片必然自由转载；学术文章Open Access ≠ 所有第三方图均可任意商用；`CC BY-NC`不应直接用于商业用途。附参考图时保存 `source_url`、作者/平台、版本、许可、使用日期、裁剪/二次编辑说明。可以**学习图的结构**并重新画原创示意，但不应规避著作权而“描摹”原图。对未确认的版权只提供可点击网址供核查。

---

## 12｜文献与来源索引（附完整链接，便于复查）

> 以下参考条目主要是**访问入口**，不能把所有来源描述为“开放版权图像”。每次绘制需再次访问相应来源并确认内容与使用条款。

### 人脑、脑深核、小脑

1. Allen Institute. **Adult Human Brain Atlas / Anatomy**. https://brain-map.org/atlases/anatomy
2. Allen Institute. **Human Brain Reference Atlas Documentation**. https://brain-map.org/support/documentation/allen-human-brain-reference-atlas
3. Jülich Brain Atlas. https://julich-brain-atlas.de/atlas
4. Pauli WM et al. **A high-resolution probabilistic in vivo atlas of human subcortical brain nuclei**. *Scientific Data*, 2018. https://pmc.ncbi.nlm.nih.gov/articles/PMC5903366/
5. Ewert S et al. **Toward defining deep brain stimulation targets in MNI space**. *NeuroImage*, 2018;170:271–282. DOI: https://doi.org/10.1016/j.neuroimage.2017.05.015
6. Telford R, Vattoth S. **MR Anatomy of Deep Brain Nuclei with Special Reference to Specific Diseases and Deep Brain Stimulation Localization**. https://pmc.ncbi.nlm.nih.gov/articles/PMC4202840/
7. Massey LA, Yousry TA. **Anatomy of the substantia nigra and subthalamic nucleus on MR imaging**. *Neuroimaging Clin N Am*, 2010. DOI: https://doi.org/10.1016/j.nic.2009.10.001
8. Diedrichsen J et al. **Imaging the deep cerebellar nuclei: a probabilistic atlas and normalization procedure**. *NeuroImage*, 2011. DOI: https://doi.org/10.1016/j.neuroimage.2010.10.035
9. Diedrichsen Lab. **SUIT Cerebellar Atlas Collection**. https://diedrichsenlab.org/imaging/atlasPackage.htm
10. de Leon AS, Das JM. **Neuroanatomy, Dentate Nucleus**. NCBI Bookshelf. https://www.ncbi.nlm.nih.gov/books/NBK554381/
11. **Neuroanatomy, Corticospinal Tract**. NCBI Bookshelf. https://www.ncbi.nlm.nih.gov/books/NBK535423/
12. **Neuroanatomy, Precentral Gyrus**. NCBI Bookshelf. https://www.ncbi.nlm.nih.gov/books/NBK544218/

### 小鼠与大鼠

13. Allen Institute. **Mouse Common Coordinate Framework 2020**, data access. https://alleninstitute.github.io/abc_atlas_access/descriptions/Allen-CCF-2020.html
14. Kleven H et al. **Waxholm Space atlas of the rat brain: a 3D atlas supporting data analysis and integration**. *Nature Methods*, 2023. https://www.nature.com/articles/s41592-023-02034-3
15. EBRAINS. **Rat Brain Atlas**. https://ebrains.eu/data-tools-services/brain-atlases/rat-brain
16. NITRC. **Waxholm Space Atlas of the Sprague Dawley Rat Brain**, shared NIfTI files. https://www.nitrc.org/projects/whs-sd-atlas/

### 脊髓、神经根、器械

17. **Neuroanatomy, Spinal Cord Morphology**. NCBI Bookshelf. https://www.ncbi.nlm.nih.gov/books/NBK545206/
18. **Physiology, Spinal Cord**. NCBI Bookshelf. https://www.ncbi.nlm.nih.gov/books/NBK544267/
19. **Neuroanatomy, Spinal Nerves**. NCBI Bookshelf. https://www.ncbi.nlm.nih.gov/books/NBK542218/
20. Rowald A et al. **Activity-dependent spinal cord neuromodulation rapidly restores trunk and leg motor functions after complete paralysis**. *Nature Medicine*, 2022. https://www.nature.com/articles/s41591-021-01663-5
21. American Spinal Injury Association. **ISNCSCI resources (2026 edition entry)**. https://asia-spinalinjury.org/isncsci-resources/
22. **The ISNCSCI Revised 2019**. https://pmc.ncbi.nlm.nih.gov/articles/PMC8152171/
23. **DBS contact-geometry modeling reference (Medtronic 3389)**. https://pmc.ncbi.nlm.nih.gov/articles/PMC3233722/
24. Lead-DBS. **Download and usage disclaimer**. https://www.lead-dbs.org/download-lead-dbs/
24a. Garner DH et al. **Anatomy, Head and Neck: Carotid Sheath**. NCBI Bookshelf. https://www.ncbi.nlm.nih.gov/books/NBK519577/
24b. **Positional Relations of the Cervical Vagus Nerve Revisited**. *Neuromodulation*, 2017. DOI: https://doi.org/10.1111/ner.12557

### 肢体生物力学

25. Wu G et al. **ISB recommendation—part I: ankle, hip, and spine**. *J Biomech*, 2002. DOI: https://doi.org/10.1016/S0021-9290(01)00222-6
26. Wu G et al. **ISB recommendation—part II: shoulder, elbow, wrist and hand**. *J Biomech*, 2005. DOI: https://doi.org/10.1016/j.jbiomech.2004.05.042
27. OpenSim. **Upper Extremity Model**. https://opensimconfluence.atlassian.net/wiki/spaces/OpenSim24/pages/54002482
27a. Open Anatomy Atlas. **BodyParts3D / Z-Anatomy online 3D anatomy reference**. https://github.com/CognitionLabSNUC/open-anatomy-atlas
28. **Assessment Methods of Post-stroke Gait: A Scoping Review**. https://pmc.ncbi.nlm.nih.gov/articles/PMC8217618/
29. **Stance and swing phase costs in human walking**. https://pmc.ncbi.nlm.nih.gov/articles/PMC2894890/
30. **Gait disorders in adults and the elderly**. https://link.springer.com/article/10.1007/s00508-016-1096-4

### 特定临床/工程示例

31. Jiang X et al. **Restoration of volitional lower-limb movement after motor-complete spinal cord injury with brain-spine interface**. *Med*, 2026, 7:101334. DOI: https://doi.org/10.1016/j.medj.2026.101334 （**PDF注明12月期次，正式在线日期需另查**）
32. Lorach H et al. **Walking naturally after spinal cord injury using a brain–spine interface**. *Nature*, 2023. DOI: https://doi.org/10.1038/s41586-023-06094-5
33. Jiang et al. 和 Lorach et al. 两篇BSI研究**硬件类别、患者背景和时间跨度不同**，绘图前必须独立看各自的主图和Methods，不得拼成“通用全植入BSI”。

---

## 13｜维护与升级约定

- **每次固定模板输出必须重读本文件**；仍需动态查原文图和新的专业来源，不得因本库有链接就跳过文献检索。
- 每次用户指出某个解剖失真时，把它登记为：`错误现象 → 正确关系 → 证据链接 → 允许的图法 → 禁止的图法`，优先修改本库对应专科条目；若通用流程有变，再同步修订 `001_公众号文稿.md`。
- 新增来源须提供准确书目信息、DOI/稳定网址、使用对象/数据空间、权限信息和**可实际核验的精确参数**。无法核实则标`待核验`，不可假填。
- 本库的“默认数值”只是**正常解剖/图谱数据或参考模型规格**，绝不自动转化成患者临床测量值。
- 用户如提供自己的患者MRI、图谱截图或论文器械照片，优先依据用户许可和图中可见证据执行**直接参照**；不要从网络随机找一张不匹配的脑图覆盖它。

**最终合格原则：先正确，后漂亮；先看图谱，后写提示词；先定一个科学重点，再构图。**
