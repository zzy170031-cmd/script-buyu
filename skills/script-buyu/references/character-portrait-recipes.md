# 真人写实人物建角与资产衍生参考（按需选用）

本卡仅适用于**真人写实题材**或需要对已有人物图做**质感洗图、真 90° 侧脸推导、三视图与换景不换人**时按需读取。非写实/动漫/国风作品仍按本剧视觉方向独立设计，不把本卡当默认画风。

## 一、去 AI 塑料感的核心皮肤与光学写法

写实人物提示词避免磨皮、统一纹理贴图与塑料高光，可按年龄与人设选用以下要素：
- **五官与比例**：保留自然不对称（`natural asymmetry`）、真实骨相与眉眼张力，禁止自动美颜、放大双眼或对称化修正。
- **皮肤与发丝**：鼻翼与内颊细腻不规则毛孔、外颊略柔和、眼睑褶皱、细唇纹、淡绒毛（`faint peach fuzz`）、局部泛红与自然不均匀光泽（`uneven natural sheen`）；发丝蓬松分离、呈自然哑光（`matte finish`）。
- **光学质感**：明确焦段（如 50mm 平视半身 / 85mm 肖像）、自然眼神光、零数码锐化（`zero digital sharpening`）、极轻克制胶片颗粒或干净实拍解析力。
- **常见负面词**：`No face reshaping, symmetry correction, eye enlargement, skin smoothing, plastic sheen, digital sharpening, beauty filters, artificial glow, text, or watermarks.`

## 二、四大高频资产衍生模板

以下模板中的年龄、性别、服装、画幅与背景均按本剧人物设定替换：

### 1. 无参考图创建真人写实角色
- **结构**：画幅与景别（如 `Photorealistic film still, 4:3 horizontal, tight head-and-shoulders portrait`）→ 年龄/体型/气质与镜头（如 `Eye-level 50mm lens, full face and both eyes visible, complete crown in frame`）→ 发型、骨相与神态（落地到眉形、下颌、眼神与微笑弧度）→ 服装细节 → 虚化环境纵深 → 柔和自然主光与眼神光 → 真实皮肤质感与负面约束。

### 2. 角色三视图（用于统一身型与服装）
- **结构**：按正面全身、侧面全身、背面全身顺序排列；纯白色背景，禁止纹理与投影，全局光照，禁止出现文字标注；注明模特身型比例（如身高、头身比）、自然站立放松姿态、五官比例精准无扭曲、手脚形态正常、真实皮肤与布料纹理。

### 3. 人物视觉洗图（单色/原图升级质感，锁脸不整容）
- **锁定句式**：`Use the supplied portrait as the sole facial identity and pose reference. Preserve exact facial proportions, natural asymmetry, eye shape and opening, gaze direction, eyebrow tension, nose, lip shape, mouth corners, jawline, chin, and apparent age. Do not redesign the face or introduce a new expression.`
- **可变项**：仅调整为所需景别（如头顶留白至锁骨/上胸，85mm 肖像）、纯白无缝棚拍背景或指定布光（如前左上方柔光箱 5200K 柔和伦勃朗光 + 轻补光 + 右后暖轮廓光），并补足真实皮肤细节。若需**原封不动只换背景**，同时锁定原头部旋转、倾斜、下巴角度、颈部姿态与服装。

### 4. 真 90° 侧脸推导（从正面/半侧参考图生成）
- **锁定句式**：`Create a single photographic portrait in a true 90-degree side profile, facing frame left/right. Show only the near eye and eyebrow, naturally foreshortened; gaze follows the nose. Keep the full forehead-to-chin silhouette inside the frame.`
- **保守推导**：明确要求基于参考图保守推导未展示的侧脸轮廓（额头、眉骨、鼻梁鼻尖、唇、下巴与下颌），延续原发型、服装、背景与柔光；负面词加入 `Avoid frontal or three-quarter views, a visible far eye, gaze toward the camera, exaggerated nose or chin projection.`
