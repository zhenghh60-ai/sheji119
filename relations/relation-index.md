# 关系索引（试点）

> 范围：第 19 章“宣传”簇 12 张卡
> 口径：`relation-types.yml` 受控谓词；每条边须有证据或显式 `needs_evidence`
> 说明：卡内 `## 关系` 是镜像；本表为试点的人工索引，不是自动生成的最终投影
> 建立日期：2026-12-02

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| british-war-propaganda-bureau | operated_by | charles-masterman | evd-uk-wpb-001 | evidence_backed_relation | 马斯特曼“指导下建立”宣传部 |
| british-war-propaganda-bureau | part_of | united-kingdom-wwi | evd-uk-wpb-001 | evidence_backed_relation | 英国建立 |
| british-war-propaganda-bureau | operationalizes | propaganda | evd-uk-wpb-002 | needs_evidence | “宣传”是本章类目，原文未用该词定义该机构 |
| uk-ministry-of-information | part_of | united-kingdom-wwi | evd-uk-moi-001 | evidence_backed_relation | 英国政府成立 |
| uk-ministry-of-information | associated_institution | british-war-propaganda-bureau | evd-uk-moi-001 | needs_evidence | 时间相继，原文未明言继承/取代 |
| uk-ministry-of-information | operationalizes | propaganda | evd-uk-moi-001 | needs_evidence | 同上，类目推断 |
| alfred-leete | creator_of | kitchener-your-country-needs-you | evd-leete-001 | evidence_backed_relation | 1916 年海报 |
| lord-kitchener | subject_of | kitchener-your-country-needs-you | evd-leete-001 | evidence_backed_relation | 海报描绘基奇纳手指指向新兵 |
| harry-hopps | creator_of | destroy-this-mad-brute | evd-brute-poster-001 | evidence_backed_relation | 霍普斯绘制 |
| kitchener-your-country-needs-you | instantiates | propaganda | evd-leete-001 | needs_evidence | 置于“宣传”节，体裁归类 |
| destroy-this-mad-brute | instantiates | enemy-dehumanization | evd-dehumanization-001 | evidence_backed_relation | 猿猴形象属“描绘成野兽” |
| destroy-this-mad-brute | instantiates | propaganda | evd-brute-poster-001 | needs_evidence | 体裁归类 |
| enemy-dehumanization | part_of | propaganda | evd-dehumanization-001 | needs_evidence | 观念作为宣传策略，原文未用“部分”表述 |
| 1917-uk-information-department | occurred_at | united-kingdom-wwi | evd-info-event-001 | evidence_backed_relation | 1917 英国政府成立信息科 |
| 1917-uk-information-department | associated_institution | uk-ministry-of-information | evd-info-event-001 | evidence_backed_relation | 成立/升级为信息部 |
| 1917-uk-information-department | associated_institution | british-war-propaganda-bureau | evd-info-event-001 | needs_evidence | 时间在前，原文未明言因果 |

## 反向边

以下反向边由 `relation-types.yml` 的 inverse 映射派生，不重复计入正式边数：

- `charles-masterman operates british-war-propaganda-bureau`
- `united-kingdom-wwi contains british-war-propaganda-bureau`
- `united-kingdom-wwi contains uk-ministry-of-information`
- `kitchener-your-country-needs-you created_by alfred-leete`
- `kitchener-your-country-needs-you has_subject lord-kitchener`
- `destroy-this-mad-brute created_by harry-hopps`
- `propaganda exemplified_by kitchener-your-country-needs-you`
- `propaganda exemplified_by destroy-this-mad-brute`
- `propaganda operationalized_by british-war-propaganda-bureau`
- `propaganda operationalized_by uk-ministry-of-information`
- `enemy-dehumanization exemplified_by destroy-this-mad-brute`
- `propaganda contains enemy-dehumanization`
- `united-kingdom-wwi scene_of 1917-uk-information-department`
- `uk-ministry-of-information associated_institution 1917-uk-information-department`
- `british-war-propaganda-bureau associated_institution 1917-uk-information-department`

---

## 第二批：武器—装甲簇

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| krupp | part_of | germany-wwi | evd-krupp-001 | evidence_backed_relation | 克虏伯为德国企业 |
| schneider-et-cie | part_of | france-wwi | evd-schneider-001 | evidence_backed_relation | 法国军火制造商 |
| vickers-sons-maxim | part_of | united-kingdom-wwi | evd-vickers-001 | evidence_backed_relation | 英国国防制造商 |
| maxim-gun | associated_work | vickers-sons-maxim | evd-maxim-001 | evidence_backed_relation | 1896 维克斯收购其生产公司，非“发明”关系 |
| vickers-gun | created_by | vickers-sons-maxim | evd-vickersgun-001 | evidence_backed_relation | 以公司命名的维氏枪 |
| maschinengewehr-08 | derived_from | maxim-gun | evd-mg08-001 | evidence_backed_relation | “几乎直接复制” |
| big-bertha | created_by | krupp | evd-bigbertha-001 | evidence_backed_relation | 克虏伯制造 |
| long-max | created_by | krupp | evd-longmax-001 | evidence_backed_relation | 克虏伯制造 |
| little-willie | predecessor_of | mark-i-tank | evd-littlewillie-001 | evidence_backed_relation | “随后第二个版本马克 I” |
| mark-i-tank | associated_work | mark-a-whippet | evd-marki-002 | evidence_backed_relation | 1917 年同批部署 |
| mark-i-tank | associated_work | battle-of-somme-tank-action | evd-marki-002 | evidence_backed_relation | 首次行动使用马克 I |
| mark-v-tank | replaces | char-schneider | evd-markv-001 | evidence_backed_relation | 法军放弃焦施耐德，选择马克 V |
| mark-v-tank | associated_work | mark-i-tank | evd-marki-001 | needs_evidence | 同属英国坦克序列，原文未明言直接继承 |
| char-schneider | created_by | schneider-et-cie | evd-charschneider-001 | evidence_backed_relation | 施耐德公司生产 |
| battle-of-somme-tank-action | occurred_at | somme | evd-somme-event-002 | evidence_backed_relation | 图注“索姆河战役” |
| mechanized-warfare | exemplified_by | big-bertha | evd-mechwar-001 | needs_evidence | 火炮作为机械化战争例证，类目推断 |
| mechanized-warfare | exemplified_by | mark-i-tank | evd-mechwar-001 | needs_evidence | 坦克作为机械化战争例证，类目推断 |

### 第二批反向边

- `germany-wwi contains krupp`
- `france-wwi contains schneider-et-cie`
- `united-kingdom-wwi contains vickers-sons-maxim`
- `vickers-sons-maxim associated_work maxim-gun`
- `vickers-sons-maxim created_by` 反向为 `vickers-gun created_by`（已在表中列正向）
- `maxim-gun successor_of maschinengewehr-08`（`derived_from` 的反向为 `source_of`）
- `krupp created_by` 反向为 `big-bertha created_by`／`long-max created_by`（已在表中列正向）
- `mark-i-tank successor_of little-willie`
- `mark-a-whippet associated_work mark-i-tank`
- `char-schneider replaced_by mark-v-tank`（受控表无 `replaced_by`，以 `replaces` 反向阅读）
- `somme scene_of battle-of-somme-tank-action`
- `big-bertha instantiates mechanized-warfare`
- `mark-i-tank instantiates mechanized-warfare`

---

## 第三批：航空簇

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| geoffrey-de-havilland | creator_of | be2-aircraft | evd-dehavilland-002 | evidence_backed_relation | BE2 为德·哈维兰第三架设计 |
| geoffrey-de-havilland | creator_of | dh4-aircraft | evd-dh4-001 | evidence_backed_relation | DH4 为其设计 |
| louis-charles-breguet | creator_of | breguet-14 | evd-breguet-002 | evidence_backed_relation | 宝玑 14 为其设计 |
| louis-charles-breguet | creator_of | autogiro | evd-autogiro-001 | evidence_backed_relation | 早期旋翼机 |
| fokker-company | associated_person | anthony-fokker | evd-fokker-001 | evidence_backed_relation | 福克在德国建厂（创办人） |
| junkers-aircraft-factory | associated_person | hugo-junkers | evd-junkers-001 | evidence_backed_relation | 容克斯在德绍建厂（创办人） |
| fokker-e1 | created_by | fokker-company | evd-fokkere1-001 | evidence_backed_relation | 福克工程团队设计/制造 |
| junkers-j1 | created_by | junkers-aircraft-factory | evd-junkersj1-001 | evidence_backed_relation | 容克斯工厂制造 |
| royal-flying-corps | operates | be2-aircraft | evd-rfc-001 | evidence_backed_relation | BE2 为标准军用飞机 |
| fokker-e1 | associated_work | interrupter-gear | evd-fokkere1-001 | evidence_backed_relation | 首装协调装置 |
| interrupter-gear | created_by | fokker-company | evd-interrupter-001 | evidence_backed_relation | 福克工程团队设计 |
| monoplane-biplane | exemplified_by | fokker-e1 | evd-monoplane-001 | evidence_backed_relation | E1 为单翼机 |
| monoplane-biplane | exemplified_by | dh4-aircraft | evd-monoplane-001 | evidence_backed_relation | DH4 为双翼机 |
| duralumin | exemplified_by | breguet-14 | evd-duralumin-001 | evidence_backed_relation | 宝玑 14 用硬铝/铝合金 |
| duralumin | exemplified_by | junkers-j1 | evd-duralumin-002 | evidence_backed_relation | 容克斯 J1 用硬铝机身 |
| zeppelin-airship | introduced_by | ferdinand-von-zeppelin | evd-zeppelin-001 | evidence_backed_relation | 以开发者命名 |
| nieuport-11-17 | associated_institution | fokker-company | evd-nieuport-001 | evidence_backed_relation | “竞争对手福克公司” |
| r80-airship | created_by | barnes-wallis | evd-r80-001 | evidence_backed_relation | 沃利斯/普拉特设计 |

### 第三批反向边

- `be2-aircraft created_by geoffrey-de-havilland`
- `dh4-aircraft created_by geoffrey-de-havilland`
- `breguet-14 created_by louis-charles-breguet`
- `autogiro created_by louis-charles-breguet`
- `anthony-fokker associated_institution fokker-company`
- `hugo-junkers associated_institution junkers-aircraft-factory`
- `be2-aircraft operated_by royal-flying-corps`
- `interrupter-gear associated_work fokker-e1`
- `fokker-company associated_person anthony-fokker`（反向仅作人物侧链接）
- `junkers-aircraft-factory associated_person hugo-junkers`
- `fokker-e1 instantiates monoplane-biplane`
- `dh4-aircraft instantiates monoplane-biplane`
- `breguet-14 instantiates duralumin`
- `junkers-j1 instantiates duralumin`
- `ferdinand-von-zeppelin introducer_of zeppelin-airship`
- `fokker-company associated_institution nieuport-11-17`
- `barnes-wallis creator_of r80-airship`

---

## 第四批：宣传海报与机构簇

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| committee-on-public-information | part_of | united-states-wwi | evd-cpi-001 | evidence_backed_relation | 1917 美国宣战后成立 |
| committee-on-public-information | operated_by | george-creel | evd-creel-001 | evidence_backed_relation | 克瑞尔率领 |
| division-of-pictorial-publicity | part_of | committee-on-public-information | evd-dpp-001 | evidence_backed_relation | CPI 下属 |
| division-of-pictorial-publicity | operated_by | charles-dana-gibson | evd-gibson-001 | evidence_backed_relation | 吉布森领导 |
| society-of-illustrators | associated_person | charles-dana-gibson | evd-soi-001 | evidence_backed_relation | 吉布森任主席 |
| poster-friends-association | part_of | germany-wwi | evd-pfa-001 | evidence_backed_relation | 德国海报委托组织 |
| parliamentary-recruiting-committee | part_of | united-kingdom-wwi | evd-prc-001 | evidence_backed_relation | 英国招募机构 |
| savile-lumley | creator_of | daddy-what-did-you-do-in-the-war | evd-lumley-001 | evidence_backed_relation | 卢姆利海报 |
| james-montgomery-flagg | creator_of | i-want-you-for-the-us-army | evd-flagg-001 | evidence_backed_relation | 弗拉格海报 |
| james-montgomery-flagg | influenced_by | alfred-leete | evd-flagg-001 | evidence_backed_relation | 概念来自利特 |
| howard-chandler-christy | creator_of | christy-navy-recruitment-poster | evd-christy-001 | evidence_backed_relation | 克里斯蒂海报 |
| henry-raleigh | creator_of | hun-or-home | evd-raleigh-001 | evidence_backed_relation | 罗利海报 |
| john-warren-norton | creator_of | keep-these-off-the-usa | evd-norton-001 | evidence_backed_relation | 诺顿海报 |
| lucian-bernhard | creator_of | bernhard-road-to-peace | evd-bernhard-poster-001 | evidence_backed_relation | 伯恩哈德海报 |
| hans-rudi-erdt | creator_of | erdt-u-boat-periscope | evd-erdt-poster-001 | evidence_backed_relation | 尔特海报 |
| ludwig-hohlwein | creator_of | hohlwein-ludendorff-fund | evd-hohlwein-poster-001 | evidence_backed_relation | 霍尔维恩海报 |
| kealy-british-womens-appeal | instantiates | propaganda | evd-kealy-poster-001 | needs_evidence | 体裁归类 |
| daddy-what-did-you-do-in-the-war | instantiates | propaganda | evd-daddy-poster-001 | needs_evidence | 体裁归类 |
| i-want-you-for-the-us-army | instantiates | propaganda | evd-iwantyou-poster-001 | needs_evidence | 体裁归类 |
| christy-navy-recruitment-poster | instantiates | propaganda | evd-christy-poster-001 | needs_evidence | 体裁归类 |
| hun-or-home | instantiates | enemy-dehumanization | evd-hun-poster-001 | evidence_backed_relation | 暴行宣传 |
| keep-these-off-the-usa | instantiates | enemy-dehumanization | evd-keep-poster-001 | evidence_backed_relation | 血靴意象 |
| bernhard-road-to-peace | instantiates | propaganda | evd-bernhard-poster-001 | needs_evidence | 体裁归类 |
| erdt-u-boat-periscope | instantiates | propaganda | evd-erdt-poster-001 | needs_evidence | 体裁归类 |
| hohlwein-ludendorff-fund | instantiates | propaganda | evd-hohlwein-poster-001 | needs_evidence | 体裁归类 |
| committee-on-public-information | operationalizes | propaganda | evd-cpi-001 | needs_evidence | 类目推断 |
| division-of-pictorial-publicity | operationalizes | propaganda | evd-dpp-001 | needs_evidence | 类目推断 |

### 第四批反向边

- `united-states-wwi contains committee-on-public-information`
- `george-creel operates committee-on-public-information`
- `committee-on-public-information contains division-of-pictorial-publicity`
- `charles-dana-gibson operates division-of-pictorial-publicity`
- `charles-dana-gibson associated_institution society-of-illustrators`
- `germany-wwi contains poster-friends-association`
- `united-kingdom-wwi contains parliamentary-recruiting-committee`
- `daddy-what-did-you-do-in-the-war created_by savile-lumley`
- `i-want-you-for-the-us-army created_by james-montgomery-flagg`
- `alfred-leete influenced james-montgomery-flagg`
- `christy-navy-recruitment-poster created_by howard-chandler-christy`
- `hun-or-home created_by henry-raleigh`
- `keep-these-off-the-usa created_by john-warren-norton`
- `bernhard-road-to-peace created_by lucian-bernhard`
- `erdt-u-boat-periscope created_by hans-rudi-erdt`
- `hohlwein-ludendorff-fund created_by ludwig-hohlwein`
- `propaganda exemplified_by` 各海报（反向）
- `enemy-dehumanization exemplified_by hun-or-home`／`keep-these-off-the-usa`

---

## 第五批：第 19 章尾批

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| archduke-franz-ferdinand | associated_person | sarajevo-assassination | evd-ferdinand-001 | evidence_backed_relation | 被刺者（人物—事件弱关系） |
| erich-maria-remarque | author_of | all-quiet-on-the-western-front | evd-remarque-001 | evidence_backed_relation | 小说作者 |
| wells-and-doyle | contributed_by | british-war-propaganda-bureau | evd-wells-doyle-001 | evidence_backed_relation | 宣传部协作者 |
| louis-raemakers | contributed_by | british-war-propaganda-bureau | evd-raemakers-001 | evidence_backed_relation | 首本小册子漫画 |
| lord-beaverbrook | operates | uk-ministry-of-information | evd-beaverbrook-001 | evidence_backed_relation | 信息部负责人 |
| lord-northcliffe | associated_person | uk-ministry-of-information | evd-northcliffe-001 | evidence_backed_relation | 信息部领导之一 |
| leyendecker-fancher-wildhack-cooper | contributed_by | division-of-pictorial-publicity | evd-leyendecker-group-001 | evidence_backed_relation | 被招募的插画家组 |
| gipkens-oppenheim | associated_person | germany-wwi | evd-gipkens-group-001 | evidence_backed_relation | 德国海报设计师组 |
| forain-faivre | associated_person | france-wwi | evd-forain-group-001 | evidence_backed_relation | 法国海报艺术家组 |
| dudovich-mauzan | associated_person | italy-wwi | evd-dudovich-group-001 | evidence_backed_relation | 意大利海报艺术家组 |
| mihaly-biro | associated_person | austria-hungary-wwi | evd-biro-001 | evidence_backed_relation | 匈牙利属奥匈帝国 |
| ua-submarine | instantiates | u-boat | evd-ua-sub-001 | evidence_backed_relation | UA 为 U 艇型号 |
| lusitania | associated_work | lusitania-sinking | evd-lusitania-001 | evidence_backed_relation | 被击沉船只 |
| sarajevo-assassination | occurred_at | sarajevo | evd-sarajevo-001 | evidence_backed_relation | 萨拉热窝 |
| sarajevo-assassination | associated_person | archduke-franz-ferdinand | evd-sarajevo-001 | evidence_backed_relation | 被刺者 |
| outbreak-of-wwi | successor_of | sarajevo-assassination | evd-outbreak-001 | evidence_backed_relation | 刺杀后战争爆发 |
| lusitania-sinking | associated_work | lusitania | evd-lusitania-event-001 | evidence_backed_relation | 击沉事件 |
| us-entry-into-wwi | predecessor_of | us-committee-on-public-information-founded | evd-us-entry-001 | needs_evidence | 参战后“立即”成立 CPI |
| us-committee-on-public-information-founded | associated_institution | committee-on-public-information | evd-cpi-founded-001 | evidence_backed_relation | 成立 CPI |
| armistice-1918 | successor_of | outbreak-of-wwi | evd-armistice-001 | evidence_backed_relation | 战争结束 |
| long-max-bombardment-of-paris | associated_work | long-max | evd-longmax-event-001 | evidence_backed_relation | 使用长马克斯 |
| long-max-bombardment-of-paris | occurred_at | paris-wwi | evd-longmax-event-001 | evidence_backed_relation | 炮击巴黎 |
| zeppelin-first-flight | associated_person | ferdinand-von-zeppelin | evd-zeppelin-flight-001 | evidence_backed_relation | 开发者 |
| zeppelin-first-flight | associated_institution | zeppelin-airship | evd-zeppelin-flight-001 | needs_evidence | 事件—类型弱关系 |
| austria-hungary-wwi | associated_person | archduke-franz-ferdinand | evd-austria-001 | evidence_backed_relation | 王位继承人 |
| u-boat | exemplified_by | ua-submarine | evd-ua-sub-001 | evidence_backed_relation | UA 为类型实例 |
| public-information | same_as | propaganda | evd-publicinfo-001 | evidence_backed_relation | 国内别称 |
| german-blackletter | exemplified_by | bernhard-road-to-peace | evd-blackletter-001 | evidence_backed_relation | 黑字母海报实例 |
| propaganda-as-psychological-warfare | part_of | propaganda | evd-psychwar-001 | evidence_backed_relation | 宣传观念 |
| pictorial-poster-over-text | associated_person | charles-dana-gibson | evd-pictorial-001 | evidence_backed_relation | 主张者 |
| blackletter-national-identity | associated_institution | german-blackletter | evd-blackletter-idea-001 | needs_evidence | 观念—字体弱关系 |
| high-speed-printing | procedure_used_by | propaganda | evd-printing-001 | evidence_backed_relation | 宣传工序 |
| aerial-leaflet-drop | procedure_used_by | propaganda | evd-leaflet-001 | evidence_backed_relation | 宣传工序 |
| the-times | associated_person | lord-northcliffe | evd-times-001 | evidence_backed_relation | 所有者 |

### 第五批反向边

- `all-quiet-on-the-western-front authored_by erich-maria-remarque`
- `british-war-propaganda-bureau contributed_by` 反向为人物侧 `contributed_by`（组条）
- `uk-ministry-of-information operated_by lord-beaverbrook`
- `uk-ministry-of-information associated_person lord-northcliffe`
- `germany-wwi associated_person gipkens-oppenheim`
- `france-wwi associated_person forain-faivre`
- `italy-wwi associated_person dudovich-mauzan`
- `austria-hungary-wwi associated_person mihaly-biro`
- `u-boat instantiates` 反向为 `ua-submarine instantiates u-boat`
- `sarajevo scene_of sarajevo-assassination`
- `paris-wwi scene_of long-max-bombardment-of-paris`
- `propaganda contains public-information`（`same_as` 反向按同义处理）
- `propaganda exemplified_by german-blackletter` 反向
- `propaganda contains propaganda-as-psychological-warfare`
- `propaganda used_by high-speed-printing`／`aerial-leaflet-drop`
- `lord-northcliffe associated_person the-times`

---

## 第 18 章第一批：苏黎世达达簇

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| hugo-ball | associated_person | cabaret-voltaire | evd-ball-001 | evidence_backed_relation | 与亨宁创立酒馆 |
| emmy-hennings | associated_person | cabaret-voltaire | evd-hennings-001 | evidence_backed_relation | 1916 年创立 |
| cabaret-voltaire | located_at | zurich | evd-cabaret-001 | evidence_backed_relation | 苏黎世 |
| cabaret-voltaire | part_of | switzerland-wwi | evd-switzerland-001 | evidence_backed_relation | 中立国中的场所 |
| tristan-tzara | associated_person | dada | evd-tzara-001 | evidence_backed_relation | 达达主要发言人 |
| tristan-tzara | associated_person | dada-magazine | evd-tzara-001 | evidence_backed_relation | 接管编辑 |
| tristan-tzara | author_of | tzara-dada-manifesto | evd-tzara-manifesto-001 | evidence_backed_relation | 1918 宣言 |
| marcel-janco | creator_of | antipyrine-cover | evd-antipyrine-001 | evidence_backed_relation | 1916 封面 |
| marcel-janco | creator_of | janco-dada-exhibition-poster | evd-janco-poster-001 | evidence_backed_relation | 1917 海报 |
| huelsenbeck-richter | associated_person | cabaret-voltaire | evd-huelsenbeck-001 | evidence_backed_relation | 达达发起人 |
| huelsenbeck-richter | associated_person | admiral-seeks-house | evd-admiral-001 | evidence_backed_relation | 胡森贝克参与同时诗 |
| hans-arp | illustrator_of | cabaret-voltaire-magazine | evd-arp-001 | evidence_backed_relation | 金箔木刻 |
| cabaret-voltaire-magazine | contains | admiral-seeks-house | evd-admiral-001 | evidence_backed_relation | 刊载同时诗 |
| dada-magazine | contains | tzara-dada-manifesto | evd-tzara-manifesto-001 | evidence_backed_relation | 第三期刊载 |
| dada | exemplified_by | dada-magazine | evd-dada-mag-001 | evidence_backed_relation | 运动主刊 |
| dada | exemplified_by | tzara-dada-manifesto | evd-tzara-manifesto-001 | evidence_backed_relation | 纲领文本 |
| simultaneous-poem | exemplified_by | admiral-seeks-house | evd-simul-poem-001 | evidence_backed_relation | 同时诗例证 |
| galerie-corray | host_of | first-dada-exhibition | evd-galerie-001 | evidence_backed_relation | 1917 首次达达展 |
| janco-dada-exhibition-poster | associated_work | first-dada-exhibition | evd-janco-poster-001 | evidence_backed_relation | 展览海报 |
| zurich | location_of | cabaret-voltaire | evd-zurich-001 | evidence_backed_relation | 城市—场所 |
| switzerland-wwi | contains | zurich | evd-switzerland-001 | evidence_backed_relation | 国家—城市 |
| founding-of-cabaret-voltaire | associated_institution | cabaret-voltaire | evd-cabaret-founding-001 | evidence_backed_relation | 1916 创立 |
| founding-of-cabaret-voltaire | occurred_at | zurich | evd-cabaret-founding-001 | evidence_backed_relation | 苏黎世 |
| first-dada-exhibition | hosted_by | galerie-corray | evd-first-dada-exhibition-001 | evidence_backed_relation | 克里美术馆 |
| first-dada-exhibition | associated_work | janco-dada-exhibition-poster | evd-first-dada-exhibition-001 | evidence_backed_relation | 展览海报 |

### 第 18 章第一批反向边

- `cabaret-voltaire associated_person hugo-ball`／`emmy-hennings`
- `dada associated_person tristan-tzara`
- `dada-magazine associated_person tristan-tzara`
- `tzara-dada-manifesto authored_by tristan-tzara`
- `antipyrine-cover created_by marcel-janco`
- `janco-dada-exhibition-poster created_by marcel-janco`
- `cabaret-voltaire-magazine illustrated_by hans-arp`
- `admiral-seeks-house part_of cabaret-voltaire-magazine`
- `tzara-dada-manifesto part_of dada-magazine`
- `dada-magazine exemplifed_by` 反向为 `dada exemplified_by dada-magazine`
- `admiral-seeks-house instantiates simultaneous-poem`
- `first-dada-exhibition scene_of galerie-corray`
- `cabaret-voltaire location_of zurich`（`located_at` 反向）
- `zurich part_of switzerland-wwi`

---

## 第 18 章第二批：立体主义／俄耳甫斯簇

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| paul-cezanne | influenced | pablo-picasso | evd-cezanne-001 | evidence_backed_relation | 形式元素为毕加索铺路 |
| paul-cezanne | influenced | georges-braque | evd-cezanne-001 | evidence_backed_relation | 同上 |
| pablo-picasso | creator_of | les-demoiselles-davignon | evd-demoiselles-001 | evidence_backed_relation | 1906/1907 |
| pablo-picasso | creator_of | still-life-with-chair-caning | evd-chair-caning-001 | evidence_backed_relation | 1912 拼贴 |
| pablo-picasso | creator_of | bottle-of-suze | evd-suze-001 | evidence_backed_relation | 1912 |
| georges-braque | creator_of | la-portugaise | evd-portugaise-001 | evidence_backed_relation | 1911 |
| georges-braque | creator_of | fruit-dish-and-glass | evd-fruit-dish-001 | evidence_backed_relation | 1912 粘贴画 |
| louis-vauxcelles | commentator_on | georges-braque | evd-vauxcelles-001 | evidence_backed_relation | “立方体”评语 |
| fernand-leger | creator_of | the-city | evd-city-001 | evidence_backed_relation | 1919 |
| fernand-leger | illustrator_of | prose-du-transsiberien | evd-leger-001 | evidence_backed_relation | 与桑德拉尔合作插图 |
| blaise-cendrars | author_of | prose-du-transsiberien | evd-prose-001 | evidence_backed_relation | 1913 |
| sonia-delaunay | creator_of | prose-du-transsiberien | evd-sonia-002 | evidence_backed_relation | 书籍设计/水彩/地图 |
| robert-delaunay | associated_person | orphism | evd-delaunay-001 | evidence_backed_relation | 领军艺术家 |
| robert-delaunay | influenced | sonia-delaunay | evd-delaunay-001 | evidence_backed_relation | 色彩理论 |
| guillaume-apollinaire | author_of | les-peintres-cubistes | evd-peintres-001 | evidence_backed_relation | 1913 |
| guillaume-apollinaire | author_of | calligrammes | evd-calligrammes-001 | evidence_backed_relation | 1916 |
| guillaume-apollinaire | creator_of | lettre-ocean | evd-lettre-001 | evidence_backed_relation | 1914 |
| guillaume-apollinaire | creator_of | il-pleut | evd-pleut-001 | evidence_backed_relation | 1916 |
| les-demoiselles-davignon | instantiates | cubism | evd-demoiselles-001 | evidence_backed_relation | 立体主义起点 |
| la-portugaise | instantiates | analytical-cubism | evd-portugaise-001 | evidence_backed_relation | 分析阶段 |
| still-life-with-chair-caning | instantiates | collage | evd-chair-caning-001 | evidence_backed_relation | 拼贴命名作 |
| fruit-dish-and-glass | instantiates | papier-colle | evd-fruit-dish-001 | evidence_backed_relation | 首幅粘贴画 |
| the-city | instantiates | synthetic-cubism | evd-city-001 | needs_evidence | 阶段归类 |
| bottle-of-suze | instantiates | synthetic-cubism | evd-suze-001 | evidence_backed_relation | 综合阶段 |
| prose-du-transsiberien | instantiates | orphism | evd-prose-001 | evidence_backed_relation | 图文/色彩配合 |
| lettre-ocean | instantiates | calligramme | evd-lettre-001 | evidence_backed_relation | 视觉诗 |
| il-pleut | instantiates | calligramme | evd-pleut-001 | evidence_backed_relation | 视觉诗 |
| cubism | has_subject | analytical-cubism | evd-analytical-001 | evidence_backed_relation | 分期 |
| cubism | has_subject | synthetic-cubism | evd-synthetic-001 | evidence_backed_relation | 分期 |
| analytical-cubism | part_of | cubism | evd-analytical-001 | evidence_backed_relation | 分期 |
| synthetic-cubism | part_of | cubism | evd-synthetic-001 | evidence_backed_relation | 分期 |
| collage | exemplified_by | still-life-with-chair-caning | evd-collage-term-001 | evidence_backed_relation | 定义例证 |
| papier-colle | exemplified_by | fruit-dish-and-glass | evd-papier-term-001 | evidence_backed_relation | 定义例证 |
| orphism | exemplified_by | prose-du-transsiberien | evd-orphism-001 | needs_evidence | 例证归类 |
| calligramme | exemplified_by | lettre-ocean | evd-calligramme-term-001 | evidence_backed_relation | 定义例证 |
| calligramme | exemplified_by | il-pleut | evd-calligramme-term-001 | evidence_backed_relation | 定义例证 |

### 第 18 章第二批反向边

- `pablo-picasso influenced_by paul-cezanne`
- `georges-braque influenced_by paul-cezanne`
- `les-demoiselles-davignon created_by pablo-picasso`
- `still-life-with-chair-caning created_by pablo-picasso`
- `bottle-of-suze created_by pablo-picasso`
- `la-portugaise created_by georges-braque`
- `fruit-dish-and-glass created_by georges-braque`
- `the-city created_by fernand-leger`
- `prose-du-transsiberien authored_by blaise-cendrars`／`created_by sonia-delaunay`
- `orphic-cubism` 相关：`orphism associated_person robert-delaunay`
- `sonia-delaunay influenced_by robert-delaunay`
- `les-peintres-cubistes has_subject cubism`／`orphism`
- `calligrammes contains lettre-ocean`／`il-pleut`
- `cubism associated_person pablo-picasso`／`georges-braque`
- `collage associated` 与 `papier-colle` 仅正文说明，不建正式边
- `orphism` 的 `exemplified_by` 反向为 `prose-du-transsiberien instantiates orphism`


---

## 第18章批次合并关系（2026-12-02）

> 由 6 个并行批次合并；证据 ID 已加批次前缀。

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| founding-of-bruecke | occurred_at | dresden | evd-evt-bruecke-founding-001 | evidence_backed_relation | 1905/来源作1995，德累斯顿结社 |
| dresden | part_of | germany-ch18 | evd-evt-dresden-001 | evidence_backed_relation | 德国城市 |
| dresden | scene_of | founding-of-bruecke | evd-evt-dresden-001 | evidence_backed_relation | 事件地点 |
| vienna-kunstschau-1908 | occurred_at | vienna | evd-evt-kunstschau-001 | evidence_backed_relation | 1908 维也纳艺术展 |
| vienna | scene_of | vienna-kunstschau-1908 | evd-evt-vienna-001 | evidence_backed_relation | 展览城市 |
| futurist-manifesto-publication | occurred_at | paris-ch18 | evd-evt-futurist-manifesto-001 | evidence_backed_relation | 巴黎《费加罗报》 |
| marinetti-london-lecture-1910 | predecessor_of | sackville-gallery-futurist-exhibition-1912 | evd-evt-marinetti-london-001 | evidence_backed_relation | 1910 朗诵→1912 画展 |
| sackville-gallery-futurist-exhibition-1912 | successor_of | marinetti-london-lecture-1910 | evd-evt-sackville-001 | evidence_backed_relation | 时间相继 |
| hylaeans-first-manifesto-1912 | occurred_at | russia-ch18 | evd-evt-hylaeans-001 | needs_evidence | 国家作为事件语境，原文未给城市 |
| armory-show-1913 | occurred_at | new-york-ch18 | evd-evt-armory-001 | evidence_backed_relation | 1913 纽约 |
| new-york-ch18 | part_of | united-states-ch18 | evd-evt-new-york-001 | evidence_backed_relation | 美国城市 |
| new-york-ch18 | scene_of | armory-show-1913 | evd-evt-new-york-001 | evidence_backed_relation | 军械库展览 |
| marinetti-russia-visit-1914 | occurred_at | russia-ch18 | evd-evt-marinetti-russia-001 | needs_evidence | 国家作为访问地 |
| russian-revolution-1917 | occurred_at | russia-ch18 | evd-evt-russian-revolution-001 | evidence_backed_relation | 1917 俄国 |
| wwi-end-futurism-second-phase | occurred_at | italy-ch18 | evd-evt-wwi-end-futurism-001 | evidence_backed_relation | 马里内蒂在意大利参战/转向 |
| france-ch18 | contains | paris-ch18 | evd-evt-france-ch18-001 | evidence_backed_relation | 先锋派中心 |
| france-ch18 | contains | estaque | evd-evt-estaque-001 | evidence_backed_relation | 布拉克创作地 |
| germany-ch18 | contains | dresden | evd-evt-germany-ch18-001 | evidence_backed_relation | 桥社所在 |
| germany-ch18 | contains | munich | evd-evt-germany-ch18-001 | evidence_backed_relation | 青骑士所在 |
| germany-ch18 | associated_institution | founding-of-bruecke | evd-evt-germany-ch18-001 | needs_evidence | 国家—事件弱关系 |
| italy-ch18 | associated_institution | wwi-end-futurism-second-phase | evd-evt-italy-ch18-001 | needs_evidence | 国家—事件弱关系 |
| russia-ch18 | associated_institution | russian-revolution-1917 | evd-evt-russia-ch18-001 | needs_evidence | 国家—事件弱关系 |
| russia-ch18 | associated_institution | hylaeans-first-manifesto-1912 | evd-evt-russia-ch18-001 | needs_evidence | 国家—事件弱关系 |
| united-kingdom-ch18 | associated_institution | sackville-gallery-futurist-exhibition-1912 | evd-evt-uk-ch18-001 | needs_evidence | 国家—事件弱关系 |
| united-states-ch18 | contains | new-york-ch18 | evd-evt-usa-ch18-001 | evidence_backed_relation | 美国城市 |
| united-states-ch18 | associated_institution | armory-show-1913 | evd-evt-usa-ch18-001 | needs_evidence | 国家—事件弱关系 |
| prague | associated_institution | cubism | evd-evt-prague-001 | needs_evidence | 地点—运动弱关系 |
| estaque | part_of | france-ch18 | evd-evt-estaque-001 | evidence_backed_relation | 法国城镇 |
| art-innovation-not-imitation | associated_person | guillaume-apollinaire | evd-ide-art-innovation-001 | evidence_backed_relation | 阿波利奈尔提出“创新而非模仿” |
| visual-layout-changes-poetry | influenced | calligramme | evd-ide-layout-poetry-001 | evidence_backed_relation | 马拉美页面布局影响视觉诗 |
| artists-social-avant-garde | associated_person | gabriel-desire-laverdant | evd-ide-artists-avant-001 | evidence_backed_relation | 拉夫丹提出艺术家社会先锋 |
| art-as-idea-readymade | associated_person | marcel-duchamp | evd-ide-art-idea-001 | evidence_backed_relation | 杜尚提出“宣布即艺术” |
| context-changes-meaning | associated_person | marcel-duchamp | evd-ide-context-meaning-001 | evidence_backed_relation | 杜尚的语境改写 |
| beauty-of-speed | associated_person | filippo-marinetti | evd-ide-speed-001 | evidence_backed_relation | 马里内蒂宣言命题 |
| beauty-of-speed | part_of | futurism | evd-ide-speed-001 | evidence_backed_relation | 未来主义美学 |
| style-change-stimulates-production | associated_person | giacomo-balla | evd-ide-style-change-001 | evidence_backed_relation | 巴拉时尚信念 |
| style-change-stimulates-production | part_of | futurism | evd-ide-style-change-001 | evidence_backed_relation | 未来主义设计主张 |
| furniture-practical-and-artistic | associated_person | pavel-janak | evd-ide-furniture-001 | evidence_backed_relation | 贾尼亚克家具论 |
| visual-layout-changes-poetry | associated_person | stephane-mallarme | evd-ide-layout-poetry-001 | evidence_backed_relation | 马拉美页面布局 |
| primitivism | associated_person | paul-gauguin | evd-ide-primitivism-001 | evidence_backed_relation | 高更塔希提 |
| primitivism | associated_institution | die-brucke | evd-ide-primitivism-002 | evidence_backed_relation | 桥社受非欧雕刻启发 |
| russian-folk-art | associated_person | goncharova-larionov | evd-ide-russian-folk-001 | evidence_backed_relation | 民间艺术/农民主题 |
| russian-folk-art | associated_institution | hylaeans | evd-ide-russian-folk-002 | evidence_backed_relation | 海琳斯的俄国文化目标 |
| african-oceanic-carving | associated_institution | die-brucke | evd-ide-african-oceanic-001 | evidence_backed_relation | 桥社形式资源 |
| african-oceanic-carving | associated_institution | dresden-ethnographic-museum | evd-ide-african-oceanic-001 | evidence_backed_relation | 收藏机构 |
| victorian-mentality | subject_of | blast | evd-ide-victorian-001 | needs_evidence | 《爆炸》宣言攻击维多利亚心态；方向按“作品有主题”理解为反向 |
| sant-elia-futurist-city | associated_person | antonio-sant-elia | evd-ide-sant-elia-001 | evidence_backed_relation | 设计者 |
| sant-elia-futurist-city | instantiates | futurism | evd-ide-sant-elia-001 | needs_evidence | 未来主义建筑实例 |
| worldbackwards | procedure_used_by | rubber-stamp-printing | evd-ide-rubber-stamp-001 | evidence_backed_relation | 《世界各地》用橡皮图章 |
| worldbackwards | procedure_used_by | stencil-printing | evd-ide-stencil-001 | evidence_backed_relation | 用模板 |
| worldbackwards | procedure_used_by | potato-cut-printing | evd-ide-potato-001 | evidence_backed_relation | 用土豆切割 |
| old-fashioned-love-game-in-hell | procedure_used_by | zinc-plate-printing | evd-ide-zinc-001 | needs_evidence | 来源称俄国未来主义书籍“有时用锌板” |
| old-fashioned-love-game-in-hell | procedure_used_by | transfer-paper-drawing | evd-ide-transfer-001 | needs_evidence | 来源描述转印纸为一般工艺，未点名该书 |
| universal-war | procedure_used_by | handmade-limited-edition | evd-ide-handmade-001 | evidence_backed_relation | 100 册手工制作 |
| paul-gauguin | influenced | ernst-ludwig-kirchner | evd-pa-gauguin-001 | evidence_backed_relation | 来源称高更为德累斯顿年轻艺术家心中的前辈 |
| ernst-ludwig-kirchner | associated_person | erich-heckel | evd-pa-kirchner-001 | evidence_backed_relation | 同属桥社发起者 |
| oskar-kokoschka | influenced_by | rudolph-von-larisch | evd-pa-larisch-001 | needs_evidence | 来源用“大概是……衍生出来的”推测语气 |
| gocar-chochol-hofman | associated_person | pavel-janak | evd-pa-gocar-001 | evidence_backed_relation | 同属布拉格捷克立体主义建筑师群 |
| filippo-marinetti | associated_person | umberto-boccioni | evd-pa-boccioni-001 | evidence_backed_relation | 马里内蒂招募薄邱尼 |
| filippo-marinetti | associated_person | carra-russolo-severini | evd-pa-carra-group-001 | evidence_backed_relation | 马里内蒂招募未来主义艺术家组 |
| filippo-marinetti | associated_person | giacomo-balla | evd-pa-balla-001 | evidence_backed_relation | 招募名单包含巴拉（弱关系） |
| antonio-sant-elia | associated_person | filippo-marinetti | evd-pa-santelia-001 | evidence_backed_relation | 马里内蒂将圣埃利亚带入未来主义 |
| giovanni-papini | associated_person | ardengo-soffici | evd-pa-papini-001 | evidence_backed_relation | 共同创办《拉谢巴》 |
| pierre-albert-birot | popularizer_of | calligramme | evd-pa-birot-001 | evidence_backed_relation | 推广多种视觉诗 |
| stephane-mallarme | predecessor_of | calligramme | evd-pa-mallarme-001 | needs_evidence | 来源称其为视觉诗先例，未用“先例”一词定义 |
| stephane-mallarme | associated_person | rimbaud-verlaine | evd-pa-rimbaud-group-001 | evidence_backed_relation | 同属象征主义/页面实验脉络 |
| giacomo-balla | creator_of | leash-in-motion | evd-pb-balla-001 | evidence_backed_relation | 1912《运动的皮带》 |
| giacomo-balla | associated_person | futurism | evd-pb-balla-001 | evidence_backed_relation | 未来主义 |
| antonio-sant-elia | associated_person | futurism | evd-pb-sant-elia-001 | evidence_backed_relation | 未来主义建筑 |
| antonio-sant-elia | associated_work | sant-elia-futurist-city | evd-pb-sant-elia-001 | evidence_backed_relation | 城市设想 |
| giovanni-papini | associated_person | lacerba | evd-pb-papini-001 | evidence_backed_relation | 创办《拉谢巴》 |
| ardengo-soffici | associated_person | lacerba | evd-pb-papini-001 | evidence_backed_relation | 创办《拉谢巴》 |
| francesco-cangiullo | creator_of | chorus-girls | evd-pb-cangiullo-001 | evidence_backed_relation | 1915 自由词图像 |
| francesco-cangiullo | creator_of | caffe-concerto | evd-pb-cangiullo-001 | evidence_backed_relation | 1919 书 |
| francesco-cangiullo | associated_person | freeword-pictures | evd-pb-cangiullo-001 | evidence_backed_relation | 自由词图像 |
| goncharova-larionov | associated_person | rayonism | evd-pb-goncharova-001 | evidence_backed_relation | 发起辐射主义 |
| goncharova-larionov | illustrator_of | worldbackwards | evd-pb-goncharova-001 | evidence_backed_relation | 《世界各地》封面 |
| kazimir-malevich | associated_person | cubism | evd-pb-malevich-001 | evidence_backed_relation | 立体主义技法 |
| kazimir-malevich | illustrator_of | piglets-lets-grumble | evd-pb-malevich-001 | evidence_backed_relation | 石版插图 |
| kazimir-malevich | illustrator_of | the-word-as-such | evd-pb-malevich-001 | evidence_backed_relation | 石版插图 |
| burliuk-brothers | member_of | hylaeans | evd-pb-burliuk-001 | evidence_backed_relation | 海琳斯成员 |
| vladimir-mayakovsky | member_of | hylaeans | evd-pb-mayakovsky-001 | evidence_backed_relation | 海琳斯成员 |
| velimir-khlebnikov | associated_person | zaum | evd-pb-khlebnikov-001 | evidence_backed_relation | 发明 zaum |
| velimir-khlebnikov | associated_person | worldbackwards | evd-pb-khlebnikov-001 | evidence_backed_relation | 1912 诗集 |
| alexei-kruchenykh | associated_person | zaum | evd-pb-kruchenykh-001 | evidence_backed_relation | 发明 zaum |
| alexei-kruchenykh | author_of | the-word-as-such | evd-pb-kruchenykh-001 | evidence_backed_relation | 1913 宣言 |
| alexei-kruchenykh | creator_of | old-fashioned-love-game-in-hell | evd-pb-kruchenykh-001 | evidence_backed_relation | 1912 手工书 |
| alexei-kruchenykh | creator_of | universal-war | evd-pb-kruchenykh-001 | evidence_backed_relation | 1916 手工书 |
| alexei-kruchenykh | creator_of | tango-with-cows | evd-pb-kruchenykh-001 | evidence_backed_relation | 1914 |
| olga-rozanova | associated_person | alexei-kruchenykh | evd-pb-rozanova-001 | evidence_backed_relation | 合作/婚姻 |
| olga-rozanova | illustrator_of | te-li-li | evd-pb-rozanova-001 | evidence_backed_relation | 手写装饰 |
| olga-rozanova | illustrator_of | universal-war | evd-pb-rozanova-001 | evidence_backed_relation | 拼贴插图 |
| vasily-kamensky | associated_person | ferroconcrete-poem | evd-pb-kamensky-001 | evidence_backed_relation | 钢筋混凝土诗 |
| vasily-kamensky | creator_of | tango-with-cows | evd-pb-kamensky-001 | evidence_backed_relation | 1914 书 |
| c-r-w-nevinson | associated_person | vorticism | evd-pb-nevinson-001 | evidence_backed_relation | 唯一英国未来主义者 |
| ezra-pound | associated_person | vorticism | evd-pb-pound-001 | evidence_backed_relation | 命名旋涡主义 |
| percy-wyndham-lewis | associated_person | vorticism | evd-pb-lewis-001 | evidence_backed_relation | 英国集团核心 |
| percy-wyndham-lewis | associated_person | blast | evd-pb-lewis-001 | evidence_backed_relation | 筹划/编辑《爆炸》 |
| percy-wyndham-lewis | associated_person | roger-fry | evd-pb-fry-001 | evidence_backed_relation | 离开欧米加工坊 |
| marcel-duchamp | associated_person | readymades | evd-pb-duchamp-001 | evidence_backed_relation | 现成品 |
| marcel-duchamp | creator_of | nude-descending-a-staircase | evd-pb-duchamp-001 | evidence_backed_relation | 1913 军械库 |
| marcel-duchamp | creator_of | porcelain-urinal | evd-pb-duchamp-001 | evidence_backed_relation | 1917 小便池 |
| marcel-duchamp | creator_of | apolinere-enameled | evd-pb-duchamp-001 | evidence_backed_relation | 改绘广告牌 |
| marcel-duchamp | creator_of | lhooq | evd-pb-duchamp-001 | evidence_backed_relation | 1919 |
| marcel-duchamp | associated_person | society-of-independent-artists | evd-pb-duchamp-001 | evidence_backed_relation | 被拒展览 |
| alfred-stieglitz | associated_person | gallery-291 | evd-pb-stieglitz-001 | evidence_backed_relation | 运营 291 画廊 |
| alfred-stieglitz | associated_person | 291-magazine | evd-pb-stieglitz-001 | evidence_backed_relation | 出版《291》 |
| marius-de-zayas | associated_person | 291-magazine | evd-pb-zayas-001 | evidence_backed_relation | 合作《291》 |
| francis-picabia | associated_person | mechanomorphic-portrait | evd-pb-picabia-001 | evidence_backed_relation | 机械化肖像 |
| francis-picabia | associated_person | 391-magazine | evd-pb-picabia-001 | evidence_backed_relation | 创办《391》 |
| francis-picabia | influenced | tristan-tzara | evd-pb-picabia-001 | evidence_backed_relation | 影响扎拉排版 |
| roger-fry | associated_person | percy-wyndham-lewis | evd-pb-fry-001 | evidence_backed_relation | 欧米加工坊 |
| die-brucke | contains | ernst-ludwig-kirchner | evd-pb-brucke-001 | evidence_backed_relation | 成员 |
| die-brucke | contains | erich-heckel | evd-pb-brucke-001 | evidence_backed_relation | 成员 |
| die-brucke | associated_institution | dresden-ethnographic-museum | evd-pb-dresden-museum-001 | evidence_backed_relation | 灵感来源 |
| der-blaue-reiter | associated_person | wassily-kandinsky | evd-pb-blaue-reiter-001 | evidence_backed_relation | 核心人物 |
| der-blaue-reiter | associated_work | blaue-reiter-almanach | evd-pb-blaue-reiter-001 | evidence_backed_relation | 年历 |
| prague-artistic-workshops | associated_person | pavel-janak | evd-pb-pud-001 | evidence_backed_relation | 创立者 |
| prague-artistic-workshops | associated_person | gocar-chochol-hofman | evd-pb-pud-001 | evidence_backed_relation | 创立者组 |
| manes-association | contains | vratislav-hugo-brunner | evd-pb-manes-001 | evidence_backed_relation | 会员 |
| hylaeans | contains | burliuk-brothers | evd-pb-hylaeans-001 | evidence_backed_relation | 成员 |
| hylaeans | contains | vladimir-mayakovsky | evd-pb-hylaeans-001 | evidence_backed_relation | 成员 |
| society-of-independent-artists | associated_person | marcel-duchamp | evd-pb-independent-artists-001 | evidence_backed_relation | 拒绝小便池 |
| gallery-291 | operated_by | alfred-stieglitz | evd-pb-gallery-291-001 | evidence_backed_relation | 斯蒂格利茨运营 |
| sackville-gallery | host_of | sackville-gallery-futurist-exhibition-1912 | evd-pb-sackville-001 | evidence_backed_relation | 1912 未来主义展 |
| italian-fascist-party | associated_person | filippo-marinetti | evd-pb-fascist-001 | evidence_backed_relation | 1919 加入 |
| expressionism | exemplified_by | der-anbruch-die-aktion-der-sturm | evd-pt-anbruch-group-001 | evidence_backed_relation | 三刊与表现主义运动相关 |
| expressionism | exemplified_by | blaue-reiter-almanach | evd-pt-blaue-reiter-001 | evidence_backed_relation | 青骑士年鉴 |
| futurism | exemplified_by | figaro-futurist-manifesto | evd-pt-figaro-manifesto-001 | evidence_backed_relation | 1909 运动宣言 |
| futurism | has_subject | words-in-freedom | evd-pt-parole-001 | evidence_backed_relation | 自由词为核心技法 |
| futurism | has_subject | simultaneity | evd-pt-simultaneity-001 | evidence_backed_relation | 同时性为核心概念 |
| futurism | associated_institution | lacerba | evd-pt-lacerba-001 | needs_evidence | 出版物—运动弱关系 |
| futurism | exemplified_by | futurist-architecture-manifesto | evd-pt-fut-arch-001 | evidence_backed_relation | 建筑纲领 |
| poesia | predecessor_of | futurism | evd-pt-poesia-001 | evidence_backed_relation | 1905 杂志为运动前身 |
| words-in-freedom | exemplified_by | technical-manifesto-of-futurist-literature | evd-pt-tech-manifesto-001 | evidence_backed_relation | 技术宣言提出自由词 |
| words-in-freedom | exemplified_by | words-in-futurist-liberty | evd-pt-words-liberty-001 | evidence_backed_relation | 1919 视觉诗集 |
| simultaneity | exemplified_by | destruction-of-syntax-manifesto | evd-pt-destruction-001 | evidence_backed_relation | 1913 宣言 |
| freeword-pictures | part_of | words-in-freedom | evd-pt-freeword-001 | needs_evidence | 从自由词扩展到图像 |
| zaum | exemplified_by | slap-in-the-face-of-public-taste | evd-pt-slap-001 | evidence_backed_relation | 1912 语言纲领 |
| zaum | exemplified_by | the-word-as-such | evd-pt-word-assuch-001 | evidence_backed_relation | 1913 宣言 |
| vorticism | exemplified_by | blast | evd-pt-blast-001 | evidence_backed_relation | 《爆炸》为阵地 |
| readymades | associated_institution | the-blind-man | evd-pt-blindman-001 | needs_evidence | 概念—出版记录弱关系 |
| mechanomorphic-portrait | exemplified_by | 291-magazine | evd-pt-mechano-001 | evidence_backed_relation | 皮比亚机械化肖像 |
| mechanomorphic-portrait | exemplified_by | 391-magazine | evd-pt-391-001 | needs_evidence | 《391》延续同一手法，原文未逐幅说明 |
| avant-garde | has_subject | expressionism | evd-pt-avantgarde-001 | needs_evidence | 概念—运动弱关系 |
| avant-garde | has_subject | futurism | evd-pt-avantgarde-001 | needs_evidence | 概念—运动弱关系 |
| avant-garde | has_subject | vorticism | evd-pt-vorticism-001 | needs_evidence | 概念—运动弱关系 |
| un-coup-de-des | predecessor_of | calligramme | evd-wrk-uncoup-001 | evidence_backed_relation | 阿波利奈尔受马拉美页面布局启发 |
| nude-descending-a-staircase | associated_work | leash-in-motion | evd-wrk-nude-001 | evidence_backed_relation | 来源明确以《拴着皮带的狗》作类比 |
| apollinaire-other-calligrammes | instantiates | calligramme | evd-wrk-other-calligrammes-001 | evidence_backed_relation | 三首均为视觉诗 |
| piglets-lets-grumble | instantiates | cubism | evd-wrk-piglets-001 | needs_evidence | 马勒维奇插图作“立体派风格”，非作品整体定义 |
| picabia-mechanomorphic-portrait | associated_work | apolinere-enameled | evd-wrk-picabia-portrait-001 | evidence_backed_relation | 来源明确把两者类比为“人的替代物/性暗示” |
| in-the-evening-lying-on-her-bed | associated_work | zang-tumb-tumb | evd-wrk-evening-001 | needs_evidence | 同作者排版实验，来源称“扩展”而非直接继承 |
| caffe-concerto | associated_work | chorus-girls | evd-wrk-caffe-001 | needs_evidence | 同作者自由词图像系列，“更多”的延续 |
| leash-in-motion | associated_work | nude-descending-a-staircase | evd-wrk-leash-001 | evidence_backed_relation | `associated_work` 反向镜像，建索引时去重 |

---

## 第17章批次合并关系（2026-12-02）

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| berlin-ch17 | part_of | germany-ch17 | evd-p17e-018 | evidence_backed_relation | 德国首都 |
| munich-ch17 | part_of | germany-ch17 | evd-p17e-019 | evidence_backed_relation | 德国城市 |
| paris-ch17 | part_of | france-ch17 | evd-p17e-020 | evidence_backed_relation | 法国首都 |
| london-ch17 | part_of | united-kingdom-ch17 | evd-p17e-021 | evidence_backed_relation | 英国首都 |
| turin-ch17 | part_of | italy-ch17 | evd-p17e-022 | evidence_backed_relation | 意大利城市 |
| milan-ch17 | part_of | italy-ch17 | evd-p17e-023 | evidence_backed_relation | 意大利城市 |
| detroit-ch17 | part_of | united-states-ch17 | evd-p17e-024 | evidence_backed_relation | 美国城市 |
| new-york-ch17 | part_of | united-states-ch17 | evd-p17e-025 | evidence_backed_relation | 美国城市 |
| founding-of-deutscher-werkbund | occurred_at | munich-ch17 | evd-p17e-013 | evidence_backed_relation | 1907 年成立大会 |
| founding-of-deutscher-werkbund | part_of | germany-ch17 | evd-p17e-013 | evidence_backed_relation | 德国组织 |
| cologne-werkbund-exhibition-1914 | part_of | germany-ch17 | evd-p17e-014 | evidence_backed_relation | 德国展会；科隆未建卡 |
| blriot-channel-crossing-1909 | associated_institution | france-ch17 | evd-p17e-015 | needs_evidence | 飞行员国籍 |
| ford-moving-assembly-line-1913 | occurred_at | detroit-ch17 | evd-p17e-016 | evidence_backed_relation | 底特律附近工厂 |
| ford-moving-assembly-line-1913 | part_of | united-states-ch17 | evd-p17e-016 | evidence_backed_relation | 美国生产制度 |
| founding-of-aiga-1914 | occurred_at | new-york-ch17 | evd-p17e-017 | evidence_backed_relation | 纽约成立 |
| founding-of-aiga-1914 | part_of | united-states-ch17 | evd-p17e-017 | evidence_backed_relation | 美国协会 |
| aeg-turbine-factory | located_at | berlin-ch17 | evd-p17e-026 | needs_evidence | AEG 语境，正文未直接写地址 |
| aeg-turbine-factory | part_of | germany-ch17 | evd-p17e-026 | evidence_backed_relation | 德国工业建筑 |
| cologne-werkbund-exhibition-building | part_of | cologne-werkbund-exhibition-1914 | evd-p17e-027 | evidence_backed_relation | 展会建筑组 |
| cologne-werkbund-exhibition-building | part_of | germany-ch17 | evd-p17e-027 | evidence_backed_relation | 德国展会建筑 |
| london-underground-graphic-environment | located_at | london-ch17 | evd-p17e-028 | evidence_backed_relation | 伦敦地铁 |
| london-underground-graphic-environment | part_of | united-kingdom-ch17 | evd-p17e-028 | evidence_backed_relation | 英国交通系统 |
| michelin | associated_person | michelin-brothers | evd-p17d-009 | evidence_backed_relation | 米其林兄弟接手家族公司 |
| michelin-brothers | associated_person | michelin | evd-p17d-028 | evidence_backed_relation | 家族经营企业 |
| pirelli | associated_institution | michelin | evd-p17d-011 | evidence_backed_relation | 充气轮胎主要竞争对手 |
| general-motors | contains | cadillac | evd-p17d-007 | evidence_backed_relation | 1908 年合并 |
| cadillac | part_of | general-motors | evd-p17d-008 | evidence_backed_relation | 1908 年并入 |
| london-underground | associated_institution | design-and-industries-association | evd-p17d-012 | needs_evidence | 皮克同时参与两者，来源未明言组织关系 |
| design-and-industries-association | associated_institution | london-underground | evd-p17d-017 | needs_evidence | 同上 |
| edouard-michelin | associated_person | andre-michelin | evd-p17a-038 | evidence_backed_relation | 米其林兄弟 |
| wilbur-wright | associated_person | orville-wright | evd-p17a-030 | evidence_backed_relation | 莱特兄弟 |
| gottlieb-daimler | associated_person | wilhelm-maybach | evd-p17a-036 | evidence_backed_relation | 内燃机合作 |
| karl-benz | associated_person | gottlieb-daimler | evd-p17a-034 | evidence_backed_relation | 竞争至 1924 年合并 |
| frank-gilbreth | associated_person | lillian-gilbreth | evd-p17a-007 | evidence_backed_relation | 夫妻/动作研究合作 |
| frederick-winslow-taylor | associated_person | frank-gilbreth | evd-p17a-006 | evidence_backed_relation | 效率运动两条路径 |
| henry-ford | associated_person | ransom-olds | evd-p17a-044 | evidence_backed_relation | 低价汽车开拓者 |
| hermann-muthesius | associated_person | henry-van-de-velde | evd-p17a-016 | evidence_backed_relation | 标准化辩论对手 |
| frank-pick | associated_person | edward-johnston | evd-p17a-021 | evidence_backed_relation | 委托铁路体 |
| frank-pick | associated_person | e-mcknight-kauffer | evd-p17a-021 | evidence_backed_relation | 委托地铁海报 |
| john-henry-patterson | associated_person | charles-kettering | evd-p17a-047 | evidence_backed_relation | 凯特林在 NCR |
| christine-frederick | influenced_by | frederick-winslow-taylor | evd-p17a-057 | evidence_backed_relation | 科学管理→家务 |
| efficiency | exemplified_by | moving-assembly-line | evd-p17f-008 | evidence_backed_relation | 效率观念的流水线例证 |
| efficiency | exemplified_by | time-study | evd-p17f-003 | evidence_backed_relation | 效率观念的时间研究例证 |
| efficiency | exemplified_by | motion-study | evd-p17f-004 | evidence_backed_relation | 效率观念的动作研究例证 |
| das-plakat | has_subject | sachplakat | evd-p17c-002 | evidence_backed_relation | 杂志推动“适当的海报派”讨论 |
| das-plakat | has_subject | gebrauchsgraphik | evd-p17c-023 | evidence_backed_relation | 杂志推广“功能性图形” |
| theory-of-advertising | predecessor_of | psychology-of-advertising | evd-p17c-007 | evidence_backed_relation | 1910 年扩展版 |
| principles-of-scientific-management | has_subject | scientific-management | evd-p17c-008 | evidence_backed_relation | 泰勒著作阐述科学管理 |
| household-engineering | has_subject | scientific-management | evd-p17c-009 | evidence_backed_relation | 把科学管理应用于家务 |
| handelsmarken-und-fabrikzeichen | has_subject | corporate-identity | evd-p17c-010 | evidence_backed_relation | 商标/企业标识著作 |
| das-englische-haus | associated_institution | standardization-typing | evd-p17c-011 | needs_evidence | 同一作者思想脉络，非直接论述 |
| scientific-management | exemplified_by | principles-of-scientific-management | evd-p17c-013 | evidence_backed_relation | 定义例证 |
| motion-study | part_of | scientific-management | evd-p17c-014 | evidence_backed_relation | 动作研究属于效率运动 |
| assembly-line | part_of | mass-production | evd-p17c-015 | evidence_backed_relation | 流水线是大规模生产的一环 |
| corporate-identity | exemplified_by | handelsmarken-und-fabrikzeichen | evd-p17c-020 | evidence_backed_relation | 定义例证 |
| gebrauchsgraphik | exemplified_by | das-plakat | evd-p17c-023 | evidence_backed_relation | 术语通过杂志传播 |
| deutscher-werkbund | associated_institution | standardization-typing | evd-p17c-018 | evidence_backed_relation | 1914 年标准化主张 |
| ford-model-t | associated_work | ford-moving-assembly-line | evd-p17b-004 | evidence_backed_relation | Model T 在该装配线生产 |
| maison-cubiste | instantiates | cubism | evd-p17b-014 | evidence_backed_relation | 立体派宅院属立体主义室内项目 |
| london-underground-roundel | associated_work | railway-typeface | evd-p17b-016 | evidence_backed_relation | 圆标与铁路体配套 |

---

## 第16章人物＋术语批关系（2026-12-02）

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| justice-ranade | associated_person | swadeshi | evd-p16a-010 | evidence_backed_relation | 拉内德提出斯瓦黛西 |
| swadeshi | associated_person | justice-ranade | evd-p16a-028 | evidence_backed_relation | 同一关系反向 |
| pramathanath-bose | associated_person | science-industries | evd-p16a-012 | evidence_backed_relation | 博斯提出科学工业 |
| science-industries | associated_person | pramathanath-bose | evd-p16a-029 | evidence_backed_relation | 反向 |
| george-birdwood | associated_person | industrial-arts | evd-p16a-008 | evidence_backed_relation | 伯德伍德的“工业艺术” |
| industrial-arts | associated_person | george-birdwood | evd-p16a-030 | evidence_backed_relation | 反向 |
| george-birdwood | associated_person | mongrel-forms | evd-p16a-008 | evidence_backed_relation | 伯德伍德谴责混合形式 |
| mongrel-forms | associated_person | george-birdwood | evd-p16a-031 | evidence_backed_relation | 反向 |
| charles-wilkins | associated_person | panchanan-karmakar | evd-p16a-014 | evidence_backed_relation | 威尔肯培训卡玛卡 |

---

## 第16章作品＋出版物＋机构批关系（2026-12-02）

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| gatling-gun | created_by | richard-gatling | evd-p16b-008 | evidence_backed_relation | 加特林专利 |
| maxim-gun-ch16 | created_by | hiram-maxim | evd-p16b-009 | evidence_backed_relation | 马克沁发明 |
| birth-of-shakuntala | created_by | raja-ravi-varma | evd-p16b-006 | evidence_backed_relation | 瓦尔玛绘画 |
| merlin-baby-food-poster | associated_work | birth-of-shakuntala | evd-p16b-007 | evidence_backed_relation | 海报基于该画 |
| osborne-ceiling | created_by | bhai-ram-singh | evd-p16b-003 | evidence_backed_relation | 孙制作 |
| grammar-of-bengali | associated_person | charles-wilkins | evd-p16b-020 | needs_evidence | 威尔肯监督孟加拉活字 |
| grammar-of-sanskrit | authored_by | charles-wilkins | evd-p16b-021 | evidence_backed_relation | 威尔肯著 |
| journal-of-indian-art-and-industry | associated_person | john-lockwood-kipling | evd-p16b-022 | evidence_backed_relation | 创刊/编辑 |
| bangkok-recorder | associated_person | dan-beach-bradley | evd-p16b-027 | evidence_backed_relation | 布莱德利出版 |
| royal-gazette-siam | associated_person | king-mongkut | evd-p16b-028 | evidence_backed_relation | 蒙固王创办 |
| calcutta-mechanics-institution | associated_person | frederick-corbyn | evd-p16b-030 | evidence_backed_relation | 柯本创办 |
| madras-school-of-art | associated_person | alexander-hunter | evd-p16b-031 | evidence_backed_relation | 亨特创办 |
| sir-jj-school | associated_person | jamshedji-jijibhai | evd-p16b-032 | evidence_backed_relation | 吉吉拜资助 |
| mayo-school-of-art | associated_person | john-lockwood-kipling | evd-p16b-033 | evidence_backed_relation | 吉卜林任教 |
| jaipur-school-of-art | associated_person | bhai-ram-singh | evd-p16b-034 | needs_evidence | 孙创办公共事业部/学校，原文未明言校长 |
| serampore-mission-press | associated_person | william-carey | evd-p16b-035 | evidence_backed_relation | 克里创办 |
| calcutta-art-studio | associated_person | annada-bagchi | evd-p16b-036 | evidence_backed_relation | 巴各吉创办 |
| ravi-varma-press | associated_person | raja-ravi-varma | evd-p16b-037 | evidence_backed_relation | 瓦尔玛创办 |
| de-beers | associated_person | cecil-rhodes | evd-p16b-038 | evidence_backed_relation | 罗兹联合创办 |

---

## 第16章尾批关系（2026-12-02）

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| 1851-great-exhibition-india | associated_person | john-forbes-royle | evd-p16c-011 | evidence_backed_relation | 罗耶尔组织印度展区 |
| 1857-indian-mutiny | associated_institution | british-india | evd-p16c-012 | needs_evidence | 事件—殖民地弱关系 |
| 1858-east-india-company-dissolution | associated_institution | east-india-company | evd-p16c-013 | evidence_backed_relation | 公司解散 |
| 1883-jaipur-exhibition | occurred_at | jaipur | evd-p16c-014 | evidence_backed_relation | 斋浦尔 |
| 1886-colonial-and-indian-exhibition | associated_work | gwalior-gate | evd-p16c-015 | evidence_backed_relation | 大门作入口 |
| 1902-hanoi-exposition | occurred_at | hanoi | evd-p16c-016 | evidence_backed_relation | 河内 |
| 1914-semarang-colonial-exhibition | occurred_at | semarang | evd-p16c-017 | evidence_backed_relation | 三宝垄 |
| british-india | associated_institution | east-india-company | evd-p16c-018 | evidence_backed_relation | 公司早期统治 |
| union-of-south-africa | contains | cape-town | evd-p16c-019 | needs_evidence | 国家—城市弱关系 |
| french-indochina | contains | hanoi | evd-p16c-020 | needs_evidence | 殖民地—城市弱关系 |
| dutch-east-indies | contains | semarang | evd-p16c-021 | needs_evidence | 殖民地—城市弱关系 |
| siam | contains | bangkok | evd-p16c-022 | needs_evidence | 王国—首都弱关系 |
| lithography-india | associated_work | birth-of-shakuntala | evd-p16c-023 | needs_evidence | 平版复制绘画 |
| batik | associated_work | javanese-batik | evd-p16c-025 | evidence_backed_relation | 工艺—织物 |
| koft-gari | associated_work | jaipur-crafts | evd-p16c-026 | evidence_backed_relation | 工艺—工艺品 |
| carpet-weaving | associated_work | indian-carpets | evd-p16c-027 | evidence_backed_relation | 工艺—织毯 |
| swadeshi-idea | same_as | swadeshi | evd-p16c-030 | evidence_backed_relation | 观念/术语同源 |
| orientalism-idea-ch16 | same_as | orientalism-ch16 | evd-p16c-032 | evidence_backed_relation | 观念/术语同源 |
| jaipur-museum | located_at | jaipur | evd-p16c-033 | evidence_backed_relation | 博物馆在城市 |
| gwalior-gate | associated_work | 1886-colonial-and-indian-exhibition | evd-p16c-034 | evidence_backed_relation | 展会入口 |

---

## 第15章人物批A关系（2026-12-02）

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| manuel-manilla | associated_person | jose-guadalupe-posada | evd-p15a-003 | evidence_backed_relation | 马尼拉教波萨达锌版雕刻 |

---

## 第15章事件/工序/观念批关系（2026-12-02）

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| 1853-perry-expedition | associated_person | matthew-perry | evd-p15e-007 | evidence_backed_relation | 佩里率舰队来航 |
| zinc-etching-ch15 | procedure_used_by | jose-guadalupe-posada | evd-p15e-008 | evidence_backed_relation | 波萨达使用锌版蚀刻 |
| zinc-etching-ch15 | variant_of | zinc-plate-printing | evd-p15e-008 | needs_evidence | 与第18章锌版印刷为同技术不同章节陈述 |
| westernization-ch15 | associated_person | fukuzawa-yukichi | evd-p15e-013 | evidence_backed_relation | 福泽支持明治西化 |

---

## 第15章地点/术语/政治主体批关系（2026-12-02）

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| mexico-city | part_of | mexico-ch15 | evd-p15d-001 | needs_evidence | 城市—国家弱关系 |
| rio-de-janeiro | part_of | brazil-ch15 | evd-p15d-002 | needs_evidence | 城市—国家弱关系 |
| recife | part_of | brazil-ch15 | evd-p15d-003 | needs_evidence | 城市—国家弱关系 |
| buenos-aires | part_of | argentina-ch15 | evd-p15d-004 | needs_evidence | 城市—国家弱关系 |
| havana | part_of | cuba-ch15 | evd-p15d-005 | needs_evidence | 城市—国家弱关系 |
| tokyo | part_of | japan-meiji | evd-p15d-006 | needs_evidence | 城市—国家弱关系 |
| yokohama | part_of | japan-meiji | evd-p15d-007 | needs_evidence | 城市—国家弱关系 |
| shanghai | part_of | china-qing | evd-p15d-008 | needs_evidence | 城市—国家弱关系 |
| hong-kong | part_of | china-qing | evd-p15d-009 | needs_evidence | 殖民地—宗主国/中国弱关系 |
| istanbul | part_of | ottoman-empire-ch15 | evd-p15d-010 | needs_evidence | 城市—帝国弱关系 |
| tehran | part_of | persia-qajar | evd-p15d-011 | needs_evidence | 城市—王朝弱关系 |
| kamon | associated_person | kanban-sign-type | evd-p15d-017 | needs_evidence | 家纹用于看板 |
| yangwu-movement | associated_institution | china-qing | evd-p15d-015 | needs_evidence | 运动—帝国弱关系 |
| meiji-restoration-term | associated_institution | japan-meiji | evd-p15d-016 | needs_evidence | 时期—国家弱关系 |

---

## 第15章出版物/机构批关系（2026-12-02）

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| el-album-mexicano | published_by | ignacio-cumplido | evd-p15c-001 | evidence_backed_relation | 甘布里多出版 |
| revista-moderna | illustrated_by | julio-ruelas | evd-p15c-002 | evidence_backed_relation | 鲁拉斯首席插图 |
| gazeta-de-rio-de-janeiro | published_by | brazilian-royal-press | evd-p15c-003 | evidence_backed_relation | 皇家印刷所出版 |
| semana-ilustrada | published_by | henrique-fleuiss | evd-p15c-004 | evidence_backed_relation | 弗洛伊斯创办 |
| revista-ilustrada | published_by | angelo-agostini | evd-p15c-005 | evidence_backed_relation | 阿格斯蒂尼创办 |
| caras-y-caretas | published_by | jose-s-alvarez | evd-p15c-006 | evidence_backed_relation | 阿尔瓦雷茨编辑 |
| seiyo-jijo | authored_by | fukuzawa-yukichi | evd-p15c-010 | evidence_backed_relation | 福泽著作 |
| seiyo-shokuju | authored_by | fukuzawa-yukichi | evd-p15c-011 | evidence_backed_relation | 福泽著作 |
| vanegas-arroyo-print-shop | operated_by | antonio-vanegas-arroyo | evd-p15c-016 | evidence_backed_relation | 阿罗约经营 |
| brazilian-royal-press | associated_person | joao-vi | evd-p15c-017 | evidence_backed_relation | 若昂六世建立 |
| tipografia-nacional | associated_person | francisco-de-paula-brito | evd-p15c-018 | evidence_backed_relation | 布里托学徒 |
| kanazawa-industrial-school | associated_person | notomi-kaijiro | evd-p15c-020 | evidence_backed_relation | 纳富建立 |
| kagawa-craft-school | associated_person | notomi-kaijiro | evd-p15c-021 | evidence_backed_relation | 纳富建立 |

---

## 第15章人物B/作品批关系（2026-12-02）

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| ignacio-cumplido | creator_of | el-album-mexicano-title-page | evd-p15b-019 | evidence_backed_relation | 甘布里多设计扉页 |
| jose-guadalupe-posada | creator_of | posada-calavera-broadside | evd-p15b-020 | evidence_backed_relation | 波萨达 calavera |
| henrique-fleuiss | creator_of | semana-ilustrada-cover | evd-p15b-021 | evidence_backed_relation | 弗洛伊斯画报封面 |
| ramon-allones | associated_work | cuban-cigar-trademarks | evd-p15b-022 | evidence_backed_relation | 阿隆尼品牌商标 |
| utagawa-yoshikazu | creator_of | foreigner-making-clothes | evd-p15b-026 | evidence_backed_relation | 歌川芳虎木版画 |
| wu-youru | associated_work | dianshizhai-pictorial-prints | evd-p15b-030 | evidence_backed_relation | 吴友如主笔 |
| zhou-muqiao | associated_person | wu-youru | evd-p15b-013 | evidence_backed_relation | 周幕桥协助吴友如 |
| katsushika-hokusai | associated_work | ukiyo-e | evd-p15b-004 | evidence_backed_relation | 北斋为浮世绘代表 |

---

## 第14章工序/观念/建筑批关系（2026-12-02）

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| lithography-ch14 | variant_of | lithography | evd-p14e-007 | needs_evidence | 第 14 章平版印刷陈述与第 17/15 章 canonical 卡为同一工艺，跨章弱关系 |
| wood-engraving-ch14 | variant_of | wood-engraving-ch16 | evd-p14e-011 | needs_evidence | 同为木口木刻（白线雕）工艺，不同章节陈述 |
| nationalism-ch14 | same_as | nationalism-ch16 | evd-p14e-013 | needs_evidence | 跨章同概念（民族主义），各章语境不同 |
| arts-and-crafts-ideal | influenced | design-education | evd-p14e-019 | needs_evidence | 拉斯金影响"在早期设计教育者中非常显著"，观念—观念弱关系 |

---

## 第14章机构/地点批关系（2026-12-02）

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| massey-harris | located_at | toronto | evd-p14c-031 | evidence_backed_relation | 多伦多总部 |
| toronto-lithographing-company | located_at | toronto | evd-p14c-034 | evidence_backed_relation | 名称明示多伦多 |
| grip-ltd | located_at | toronto | evd-p14c-036 | evidence_backed_relation | 位于多伦多 |
| newport-railway-workshops | located_at | melbourne | evd-p14c-038 | evidence_backed_relation | 墨尔本附近 |
| daniel-white-co | located_at | melbourne | evd-p14c-012 | evidence_backed_relation | 墨尔本的 |
| duncan-and-fraser | located_at | adelaide | evd-p14c-015 | evidence_backed_relation | 阿德莱德的 |
| wallach-brothers | located_at | sydney | evd-p14c-009 | evidence_backed_relation | 悉尼的 |
| kosmic-co | located_at | sydney | evd-p14c-043 | evidence_backed_relation | 在悉尼 |
| mashman-brothers | located_at | sydney | evd-p14c-044 | evidence_backed_relation | 悉尼附近 |
| australian-glass-company | located_at | sydney | evd-p14c-045 | needs_evidence | 原文只写「附近」（相对罗斯悉尼工厂），未明言悉尼 |
| tonson-garlick | located_at | auckland | evd-p14c-046 | evidence_backed_relation | 奥克兰的 |
| scoullar-and-chisholm | located_at | dunedin | evd-p14c-047 | evidence_backed_relation | 建于达尼丁 |
| phoenix-foundry | associated_institution | newport-railway-workshops | evd-p14c-038 | evidence_backed_relation | 「最主要的竞争者」 |

---

## 第14章人物批关系（2026-12-02）

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| john-wrathall-bull | associated_person | john-ridley | evd-p14a-015 | evidence_backed_relation | 小麦剥离机独立构想者 |
| richard-smith | associated_person | clarence-smith | evd-p14a-019 | evidence_backed_relation | 垦荒犁共同发明 |
| georges-edouard-desbarats | associated_person | william-leggo | evd-p14a-010 | evidence_backed_relation | 1869 网版插图合作 |
| william-davidson | associated_person | thomas-brydone | evd-p14a-029 | evidence_backed_relation | “达尼丁”号冻肉首运 |
| blamire-young | associated_person | norman-lindsay | evd-p14a-025 | evidence_backed_relation | 杨的海报工作室成员 |
| william-cornelius-van-horne | associated_person | george-ham | evd-p14a-009 | needs_evidence | CPR 宣传（间接，经戴维·麦克尼克尔） |

---

## 第14章术语/政治主体/事件批关系（2026-12-02）

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| settler-colony | exemplified_by | dominion-of-canada | evd-p14d-010 | evidence_backed_relation | 加拿大属开拓型殖民地 |
| settler-colony | exemplified_by | commonwealth-of-australia | evd-p14d-010 | evidence_backed_relation | 澳大利亚属开拓型殖民地 |
| settler-colony | exemplified_by | new-zealand | evd-p14d-010 | evidence_backed_relation | 新西兰属开拓型殖民地 |
| federation | exemplified_by | dominion-of-canada | evd-p14d-013 | evidence_backed_relation | 1867 联邦构成自治领 |
| federation | exemplified_by | commonwealth-of-australia | evd-p14d-012 | evidence_backed_relation | 1901 六殖民地联邦 |
| cpr-completion-1885 | part_of | dominion-of-canada | evd-p14d-005 | evidence_backed_relation | 铁路连接各省 |
| dunedin-new-zealand-exhibition-1865 | part_of | new-zealand | evd-p14d-008 | evidence_backed_relation | 新西兰首次大型展会 |
| canadian-confederation-1867 | associated_institution | dominion-of-canada | evd-p14d-004 | needs_evidence | 事件—政治主体弱关系 |
| australian-federation-1901 | associated_institution | commonwealth-of-australia | evd-p14d-006 | needs_evidence | 事件—政治主体弱关系 |
| treaty-of-waitangi-1840 | associated_institution | new-zealand | evd-p14d-007 | needs_evidence | 事件—政治主体弱关系 |
| nationalism-ch14 | exemplified_by | white-australia-policy | evd-p14d-016 | needs_evidence | 政策为民族主义表现（弱） |

---

## 第14章作品/出版物批关系（2026-12-02）

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| cpr-poster | uses_procedure | lithography | evd-p14b-015 | evidence_backed_relation | 旅行海报充分利用平版印刷术 |

---

## 第13章人物B批关系（2026-12-02）

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| nathaniel-currier | associated_person | james-ives | evd-p13b-014 | evidence_backed_relation | 1857 年合伙建立柯里尔和艾伍兹 |
| nikola-tesla | associated_person | george-westinghouse | evd-p13b-007 | needs_evidence | 特斯拉交流电系统成为威斯汀豪斯公司重要成就，人物间为弱关系 |
| will-bradley | associated_person | bruce-rogers | evd-p13b-020 | needs_evidence | 同为斯通和金博尔公司委托的书装设计师（L748 仅并提） |
| will-bradley | associated_person | frederic-goudy | evd-p13b-020 | needs_evidence | 同属芝加哥独立设计师（L822 并提“弗莱德·高迪和威尔·布拉德利一类”） |

---

## 第13章人物A批关系（2026-12-02）

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| gustave-herter | associated_person | christian-herter | evd-p13a-007 | evidence_backed_relation | 同父异母兄弟，共同经营赫特兄弟装饰公司 |
| candace-wheeler | associated_person | louis-comfort-tiffany | evd-p13a-021 | evidence_backed_relation | 1879 合作，1883 分道扬镳 |
| marie-louise-mclaughlin | influenced | maria-longworth-nichols | evd-p13a-024 | evidence_backed_relation | 麦克劳林釉下彩试验促使尼克尔斯建立鲁克伍德陶瓷厂 |
| joseph-whitworth | associated_person | george-wallis | evd-p13a-014 | evidence_backed_relation | 同任英国政府派赴纽约的观察员 |
| w-e-b-du-bois | associated_person | booker-t-washington | evd-p13a-020 | evidence_backed_relation | 黑人教育路线分歧对立（文理 vs 技艺） |
| elbert-hubbard | associated_person | dard-hunter | evd-p13a-029 | evidence_backed_relation | 哈伯德雇佣并派遣亨特赴纽约学铅条镶嵌玻璃 |

---
## 第13章机构/地点批关系（2026-12-02）

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| philadelphia-school-of-design-for-women | located_at | philadelphia-ch13 | evd-p13d-019 | evidence_backed_relation | 名称明示费城 |
| new-england-school-of-design-for-women | located_at | boston-ch13 | evd-p13d-021 | evidence_backed_relation | 1851 创建于波士顿 |
| cooper-union | located_at | new-york-ch13 | evd-p13d-023 | evidence_backed_relation | 纽约设计学校并入 |
| tuskegee-normal-and-industrial-institute | located_at | tuskegee-ch13 | evd-p13d-025 | evidence_backed_relation | 塔斯基吉建立 |
| rookwood-pottery | located_at | cincinnati-ch13 | evd-p13d-028 | evidence_backed_relation | 辛辛那提的鲁克伍德 |
| society-of-decorative-art | located_at | new-york-ch13 | evd-p13d-030 | evidence_backed_relation | 纽约建立 |
| herter-brothers | located_at | new-york-ch13 | evd-p13d-035 | evidence_backed_relation | 纽约赫特兄弟装饰公司 |
| ah-andrews-co | located_at | chicago-ch13 | evd-p13d-037 | evidence_backed_relation | 芝加哥最大 |
| grand-rapids-chair-company | located_at | grand-rapids-ch13 | evd-p13d-039 | evidence_backed_relation | 名称明示大急流城 |
| harper-and-brothers | located_at | new-york-ch13 | evd-p13d-002 | evidence_backed_relation | L740 明列纽约出版公司 |
| currier-and-ives | located_at | new-york-ch13 | evd-p13d-042 | evidence_backed_relation | 1834 纽约创业 |
| l-prang-and-co | located_at | boston-ch13 | evd-p13d-044 | evidence_backed_relation | 1860 波士顿创建 |
| shaker-communities | located_at | new-lebanon-ch13 | evd-p13d-013 | needs_evidence | 新黎巴嫩为家具中心，但社群跨 18 定居点 |
| westinghouse-electric-company | associated_institution | general-electric-company | evd-p13d-052 | evidence_backed_relation | 与通用电气竞争中败北 |

---
## 第13章术语/工序/观念/事件批关系（2026-12-02）

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| chromolithography-ch13 | variant_of | chromolithography | evd-p13e-004 | needs_evidence | 第 13 章与第 17 章陈述同一彩色平版工艺，跨章弱关系 |
| halftone-ch13 | variant_of | halftone | evd-p13e-006 | needs_evidence | 第 13 章与第 14 章陈述同一网版工艺，跨章弱关系 |
| design-reform-ch13 | variant_of | design-reform | evd-p13e-023 | needs_evidence | 第 13 章与第 17 章同概念不同语境，跨章弱关系 |
| efficiency-ch13 | variant_of | efficiency | evd-p13e-025 | needs_evidence | 第 13 章与第 17 章同概念不同语境，跨章弱关系 |
| efficiency-ch13 | exemplified_by | patent-furniture | evd-p13e-025 | evidence_backed_relation | 功效是专利家具繁荣的根基（L428） |
| consumer-culture | exemplified_by | 1876-philadelphia-centennial-exhibition | evd-p13e-027 | evidence_backed_relation | 百年博览会廉价产品标志大众消费社会（L80） |
| arts-and-crafts-movement-ch13 | exemplified_by | mission-style | evd-p13e-024 | needs_evidence | 传教士风格为美国工艺美术运动商业风格之一（L217/L231 弱关系） |
| arts-and-crafts-movement-ch13 | has_subject | democratic-art | evd-p13e-024 | needs_evidence | 民主艺术为工艺美术运动理念的延伸（L217/L233 弱关系） |

---

## 第13章补卡关系（2026-12-02）

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| democratic-art-idea-ch13 | same_as | democratic-art | evd-p13f-001 | evidence_backed_relation | 观念/术语同源 |

---

## 第12章人物A批关系（2026-12-02）

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| victor-horta | influenced | hector-guimard | evd-p12a-002 | evidence_backed_relation | 吉玛德在巴黎吸收霍塔鞭形线；相传霍塔语 |
| otto-wagner | influenced | josef-hoffmann | evd-p12a-039 | evidence_backed_relation | 奥布里兹和霍夫曼是瓦格纳的学生和宠儿 |
| otto-wagner | influenced | joseph-maria-olbrich | evd-p12a-039 | evidence_backed_relation | 同上 |
| josef-hoffmann | associated_person | koloman-moser | evd-p12a-039 | evidence_backed_relation | 1903 共同创建维也纳工作室 |
| charles-rennie-mackintosh | associated_person | margaret-macdonald | evd-p12a-037 | evidence_backed_relation | 夫妻，二人经常合作 |
| charles-rennie-mackintosh | influenced | josef-hoffmann | evd-p12a-040 | evidence_backed_relation | 霍夫曼方块装饰受麦金托什启发 |
| adolf-loos | associated_person | josef-hoffmann | evd-p12a-049 | evidence_backed_relation | 卢斯为霍夫曼对手，撰文讽刺 |
| emile-galle | influenced | louis-majorelle | evd-p12a-023 | evidence_backed_relation | 马若雷勒在葛莱影响下成为南锡最重要家具设计师 |
| eugene-grasset | influenced | georges-auriol | evd-p12a-030 | evidence_backed_relation | 奥理奥勒通过格拉谢特对字体产生兴趣 |
| siegfried-bing | associated_person | henry-van-de-velde-ch12 | evd-p12a-005 | evidence_backed_relation | 宾 1896 邀请维尔德为新艺术商店设计房间 |
| henry-van-de-velde-ch12 | associated_person | gustave-serrurier-bovy | evd-p12a-008 | evidence_backed_relation | 一同为刚果博览会设计与建造展厅 |
| peter-behrens-ch12 | associated_person | richard-riemerschmid | evd-p12a-053 | evidence_backed_relation | 同为工作室联合会创立成员 |
| octave-maus | associated_person | henry-van-de-velde-ch12 | evd-p12a-013 | needs_evidence | 麦斯任二十人秘书，维尔德 1888 加入该团体（同段 L29，未明言直接交往） |

---

## 第11章出版物/作品批关系（2026-12-02）

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| l-illustrazione-italiana | associated_work | la-tribuna-illustrata | evd-p11c-029 | needs_evidence | 来源称其为意大利第一/第二份主要画报，未明言继承 |
| l-illustrazione-italiana | associated_work | la-domenica-del-corriere | evd-p11c-029 | needs_evidence | 第一/第三份主要画报，序列弱关系 |
| la-tribuna-illustrata | associated_work | la-domenica-del-corriere | evd-p11c-030 | needs_evidence | 第二/第三份主要画报，序列弱关系 |
| kunstgewerbeblatt | associated_work | kunst-und-gewerbe | evd-p11c-025 | needs_evidence | 来源并列提及的两份德国应用艺术杂志 |

---

## 第10章批次关系（2026-12-03）

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| craft-ideal | part_of | arts-and-crafts-movement-ch10 | evd-p10e-020 | needs_evidence | 观念作为运动共同信念（L35/L39），原文未用"部分"表述 |
| material-honesty | part_of | arts-and-crafts-movement-ch10 | evd-p10e-022 | needs_evidence | 拉斯金准则后来成为指导运动实践的标志性准则（L11） |
| nature-of-gothic | has_subject | critique-of-division-of-labor | evd-p10e-023 | needs_evidence | 拉斯金在"哥特艺术的本质"中提出劳动分工侵害自尊（L15） |
| arts-and-crafts-movement-ch10 | variant_of | arts-and-crafts-movement | evd-p10e-001 | needs_evidence | 第 10 章为首现章节，第 14 章已有 canonical 卡，跨章同概念 |
| craft-ideal | variant_of | arts-and-crafts-ideal | evd-p10e-020 | needs_evidence | 手工艺理想与工艺美术理想同概念，第 14 章为区域传播语境 |
| wood-engraving-ch10 | variant_of | wood-engraving | evd-p10e-019 | needs_evidence | 同为木刻工艺，不同章节陈述 |
| design-reform-ch10 | variant_of | design-reform | evd-p10e-024 | needs_evidence | 第 10 章科尔设计改革与第 17 章 canonical 卡同概念不同语境 |

---

## 第4章人物/家族批关系（2026-12-03）

| 源 ku | 谓词 | 目标 ku | 证据 | review_status | 说明 |
|---|---|---|---|---|---|
| robert-grosseteste | influenced | roger-bacon | evd-p4a-009 | evidence_backed_relation | 格罗斯泰斯特是培根老师 |
| duc-de-berry | associated_person | limbourg-brothers | evd-p4a-011 | evidence_backed_relation | 委托林堡兄弟 |
