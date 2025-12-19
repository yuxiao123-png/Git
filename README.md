[index.html.txt](https://github.com/user-attachments/files/24260487/index.html.txt)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SCL-90 症状自评量表（带详细得分分析）</title>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/jspdf/2.5.1/jspdf.umd.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2canvas/1.4.1/html2canvas.min.js"></script>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: "Microsoft YaHei", sans-serif;
        }
        body {
            max-width: 1000px;
            margin: 2rem auto;
            padding: 0 1rem;
            background-color: #f5f5f5;
        }
        .header {
            text-align: center;
            margin-bottom: 2rem;
        }
        .header p {
            margin-top: 0.5rem;
            color: #666;
        }
        .scale-desc {
            background-color: #fff;
            padding: 1rem;
            border-radius: 8px;
            margin-bottom: 1.5rem;
            line-height: 1.6;
        }
        .question-container {
            background-color: #fff;
            padding: 1.5rem;
            border-radius: 8px;
            margin-bottom: 1.5rem;
        }
        .question {
            margin-bottom: 1rem;
            padding-bottom: 1rem;
            border-bottom: 1px solid #eee;
        }
        .question:last-child {
            border-bottom: none;
        }
        .question p {
            margin-bottom: 0.5rem;
            font-weight: 500;
        }
        .options {
            display: flex;
            flex-wrap: wrap;
            gap: 1rem;
        }
        .options label {
            cursor: pointer;
            padding: 0.3rem 0.8rem;
            border: 1px solid #ddd;
            border-radius: 4px;
        }
        .options input:checked + label {
            background-color: #4285f4;
            color: #fff;
            border-color: #4285f4;
        }
        .options input {
            display: none;
        }
        .btn-group {
            display: flex;
            justify-content: center;
            gap: 1rem;
            margin: 2rem auto;
        }
        .btn {
            width: 200px;
            height: 45px;
            line-height: 45px;
            background-color: #4285f4;
            color: #fff;
            border: none;
            border-radius: 8px;
            font-size: 1rem;
            cursor: pointer;
            transition: background-color 0.3s;
        }
        .btn:hover {
            background-color: #3367d6;
        }
        .export-btn {
            background-color: #2ecc71;
        }
        .export-btn:hover {
            background-color: #27ae60;
        }
        .result-section {
            background-color: #fff;
            padding: 2rem;
            border-radius: 8px;
            display: none;
            margin-top: 2rem;
        }
        .result-section h2 {
            text-align: center;
            margin-bottom: 1.5rem;
        }
        .factor-table {
            width: 100%;
            border-collapse: collapse;
            margin-bottom: 1.5rem;
        }
        .factor-table th, .factor-table td {
            border: 1px solid #ddd;
            padding: 0.8rem;
            text-align: center;
        }
        .factor-table th {
            background-color: #f8f9fa;
        }
        .factor-name {
            color: #4285f4;
            text-decoration: underline;
            cursor: pointer;
        }
        .result-desc {
            line-height: 1.8;
            color: #333;
            margin-bottom: 1.5rem;
        }
        .result-desc strong {
            color: #d9534f;
        }
        /* 新增详细分析样式 */
        .detailed-analysis {
            background-color: #f0f8ff;
            padding: 1.5rem;
            border-radius: 8px;
            margin-top: 2rem;
        }
        .detailed-analysis h3 {
            color: #2c3e50;
            margin-bottom: 1rem;
            text-align: center;
        }
        .factor-analysis {
            margin-bottom: 1rem;
            padding-bottom: 1rem;
            border-bottom: 1px dashed #ccc;
        }
        .factor-analysis:last-child {
            border-bottom: none;
        }
        .factor-analysis h4 {
            color: #34495e;
            margin-bottom: 0.5rem;
        }
        .factor-analysis p {
            line-height: 1.6;
        }
        .suggestion {
            color: #27ae60;
            font-weight: 500;
        }
        /* 弹窗样式 */
        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.5);
            z-index: 1000;
        }
        .modal-content {
            background-color: #fff;
            margin: 15% auto;
            padding: 2rem;
            width: 80%;
            max-width: 500px;
            border-radius: 8px;
            position: relative;
        }
        .close-modal {
            position: absolute;
            top: 1rem;
            right: 1rem;
            font-size: 1.5rem;
            cursor: pointer;
            color: #666;
        }
        .close-modal:hover {
            color: #000;
        }
        .term-title {
            font-size: 1.2rem;
            font-weight: bold;
            margin-bottom: 1rem;
            color: #333;
        }
        .term-desc {
            line-height: 1.6;
            color: #555;
        }
    </style>
</head>
<body>
    <div class="header">
        <h1>SCL-90 症状自评量表</h1>
        <p>请根据最近一周内的实际感受，选择最符合的选项</p>
    </div>

    <div class="scale-desc">
        <p><strong>评分说明：</strong> 1=没有，2=很轻，3=中等，4=偏重，5=严重</p>
        <p><strong>量表说明：</strong> 该量表包含9个因子，分别为躯体化、强迫症状、人际关系敏感、抑郁、焦虑、敌对、恐怖、偏执、精神病性，用于评估心理健康状况。<br>
        <span style="color: #4285f4;">提示：结果中点击因子名称可查看专业释义</span></p>
    </div>

    <div class="question-container" id="questionContainer">
        <!-- 题目会通过JS动态生成 -->
    </div>

    <div class="btn-group">
        <button class="btn" onclick="calculateResult()">提交测评</button>
        <button class="btn export-btn" onclick="exportPDF()" style="display: none;" id="exportBtn">导出PDF报告</button>
    </div>

    <div class="result-section" id="resultSection">
        <h2>SCL-90 测评结果分析</h2>
        <table class="factor-table">
            <thead>
                <tr>
                    <th>因子名称</th>
                    <th>因子分</th>
                    <th>结果判断</th>
                </tr>
            </thead>
            <tbody id="resultTableBody">
                <!-- 结果会通过JS动态生成 -->
            </tbody>
        </table>
        <div class="result-desc" id="resultDesc">
            <!-- 总述结果会通过JS动态生成 -->
        </div>
        <!-- 新增详细分析区域 -->
        <div class="detailed-analysis" id="detailedAnalysis">
            <h3>分因子深度分析与建议</h3>
            <!-- 详细分析内容会动态生成 -->
        </div>
    </div>

    <!-- 术语解释弹窗 -->
    <div class="modal" id="termModal">
        <div class="modal-content">
            <span class="close-modal" onclick="closeModal()">&times;</span>
            <div class="term-title" id="modalTitle"></div>
            <div class="term-desc" id="modalDesc"></div>
        </div>
    </div>

    <script>
        // SCL-90 90道题目及对应因子
        const scl90Questions = [
            { id: 1, text: "头痛", factor: "躯体化" },
            { id: 2, text: "神经过敏，心中不踏实", factor: "焦虑" },
            { id: 3, text: "头脑中有不必要的想法或字句盘旋", factor: "强迫症状" },
            { id: 4, text: "头晕或晕倒", factor: "躯体化" },
            { id: 5, text: "对异性的兴趣减退", factor: "抑郁" },
            { id: 6, text: "对旁人责备求全", factor: "人际关系敏感" },
            { id: 7, text: "感到别人能控制你的思想", factor: "偏执" },
            { id: 8, text: "责怪别人制造麻烦", factor: "敌对" },
            { id: 9, text: "忘记性大", factor: "躯体化" },
            { id: 10, text: "担心自己的衣饰整齐及仪态的端正", factor: "强迫症状" },
            { id: 11, text: "容易烦恼和激动", factor: "敌对" },
            { id: 12, text: "胸痛", factor: "躯体化" },
            { id: 13, text: "害怕空旷的场所或街道", factor: "恐怖" },
            { id: 14, text: "感到自己的精力下降，活动减慢", factor: "抑郁" },
            { id: 15, text: "想结束自己的生命", factor: "抑郁" },
            { id: 16, text: "听到旁人听不到的声音", factor: "精神病性" },
            { id: 17, text: "发抖", factor: "躯体化" },
            { id: 18, text: "感到大多数人都不可信任", factor: "偏执" },
            { id: 19, text: "胃口不好", factor: "躯体化" },
            { id: 20, text: "容易哭泣", factor: "抑郁" },
            { id: 21, text: "同异性相处时感到害羞不自在", factor: "人际关系敏感" },
            { id: 22, text: "感到受骗，中了圈套或有人想抓住你", factor: "偏执" },
            { id: 23, text: "无缘无故地突然感到害怕", factor: "焦虑" },
            { id: 24, text: "自己不能控制地大发脾气", factor: "敌对" },
            { id: 25, text: "怕单独出门", factor: "恐怖" },
            { id: 26, text: "经常责怪自己", factor: "抑郁" },
            { id: 27, text: "腰痛", factor: "躯体化" },
            { id: 28, text: "感到难以完成任务", factor: "抑郁" },
            { id: 29, text: "感到孤独", factor: "抑郁" },
            { id: 30, text: "感到苦闷", factor: "抑郁" },
            { id: 31, text: "过分担忧", factor: "焦虑" },
            { id: 32, text: "对事物不感兴趣", factor: "抑郁" },
            { id: 33, text: "感到害怕", factor: "焦虑" },
            { id: 34, text: "你的感情容易受到伤害", factor: "人际关系敏感" },
            { id: 35, text: "旁人能知道你的私下想法", factor: "精神病性" },
            { id: 36, text: "感到别人不理解你、不同情你", factor: "人际关系敏感" },
            { id: 37, text: "感到人们对你不友好，不喜欢你", factor: "人际关系敏感" },
            { id: 38, text: "做事必须做得很慢以保证做得正确", factor: "强迫症状" },
            { id: 39, text: "心跳得很厉害", factor: "躯体化" },
            { id: 40, text: "恶心或胃部不舒服", factor: "躯体化" },
            { id: 41, text: "感到比不上他人", factor: "人际关系敏感" },
            { id: 42, text: "肌肉酸痛", factor: "躯体化" },
            { id: 43, text: "感到有人在监视你、谈论你", factor: "偏执" },
            { id: 44, text: "难以入睡", factor: "睡眠障碍" },
            { id: 45, text: "做事必须反复检查", factor: "强迫症状" },
            { id: 46, text: "难以做出决定", factor: "强迫症状" },
            { id: 47, text: "怕乘电车、公共汽车、地铁或火车", factor: "恐怖" },
            { id: 48, text: "呼吸有困难", factor: "躯体化" },
            { id: 49, text: "一阵阵发冷或发热", factor: "躯体化" },
            { id: 50, text: "因为感到害怕而避开某些东西、场合或活动", factor: "恐怖" },
            { id: 51, text: "脑子变空了", factor: "抑郁" },
            { id: 52, text: "身体发麻或刺痛", factor: "躯体化" },
            { id: 53, text: "喉咙有梗塞感", factor: "躯体化" },
            { id: 54, text: "感到前途没有希望", factor: "抑郁" },
            { id: 55, text: "不能集中注意力", factor: "强迫症状" },
            { id: 56, text: "感到身体的某一部分软弱无力", factor: "躯体化" },
            { id: 57, text: "感到紧张或容易紧张", factor: "焦虑" },
            { id: 58, text: "感到手或脚发重", factor: "躯体化" },
            { id: 59, text: "想到死亡的事", factor: "抑郁" },
            { id: 60, text: "吃得太多", factor: "躯体化" },
            { id: 61, text: "当别人看着你或谈论你时感到不自在", factor: "人际关系敏感" },
            { id: 62, text: "有一些不属于你自己的想法", factor: "精神病性" },
            { id: 63, text: "有想打人或伤害他人的冲动", factor: "敌对" },
            { id: 64, text: "醒得太早", factor: "睡眠障碍" },
            { id: 65, text: "必须反复洗手、点数目或触摸某些东西", factor: "强迫症状" },
            { id: 66, text: "睡得不稳不深", factor: "睡眠障碍" },
            { id: 67, text: "有想摔坏或破坏东西的冲动", factor: "敌对" },
            { id: 68, text: "有一些别人没有的想法或念头", factor: "精神病性" },
            { id: 69, text: "感到对别人神经过敏", factor: "人际关系敏感" },
            { id: 70, text: "在商店或电影院等人多的地方感到不自在", factor: "恐怖" },
            { id: 71, text: "感到任何事情都很困难", factor: "抑郁" },
            { id: 72, text: "一阵阵恐惧或惊恐", factor: "焦虑" },
            { id: 73, text: "感到在公共场合吃东西很不舒服", factor: "恐怖" },
            { id: 74, text: "经常与人争论", factor: "敌对" },
            { id: 75, text: "单独一人时神经很紧张", factor: "焦虑" },
            { id: 76, text: "别人对你的成绩没有做出恰当的评价", factor: "人际关系敏感" },
            { id: 77, text: "即使和别人在一起也感到孤单", factor: "抑郁" },
            { id: 78, text: "感到坐立不安、心神不定", factor: "焦虑" },
            { id: 79, text: "感到自己没有什么价值", factor: "抑郁" },
            { id: 80, text: "感到熟悉的东西变成陌生或不像是真的", factor: "精神病性" },
            { id: 81, text: "大叫或摔东西", factor: "敌对" },
            { id: 82, text: "害怕会在公共场合晕倒", factor: "恐怖" },
            { id: 83, text: "感到别人想占你的东西", factor: "偏执" },
            { id: 84, text: "为一些有关“性”的想法而很苦恼", factor: "强迫症状" },
            { id: 85, text: "你认为应该因为自己的过错而受到惩罚", factor: "抑郁" },
            { id: 86, text: "感到要赶快把事情做完", factor: "强迫症状" },
            { id: 87, text: "感到自己的身体有严重问题", factor: "躯体化" },
            { id: 88, text: "从未感到和其他人很亲近", factor: "人际关系敏感" },
            { id: 89, text: "感到自己有罪", factor: "抑郁" },
            { id: 90, text: "感到自己的脑子有毛病", factor: "精神病性" }
        ];

        // 因子题目数量配置
        const factorConfig = {
            "躯体化": 12,
            "强迫症状": 10,
            "人际关系敏感": 9,
            "抑郁": 13,
            "焦虑": 10,
            "敌对": 6,
            "恐怖": 7,
            "偏执": 6,
            "精神病性": 10,
            "睡眠障碍": 3
        };

        // 专业术语解释库
        const termExplain = {
            "躯体化": "指心理压力或情绪问题转化为身体不适的症状，如头痛、胸闷、乏力等，经医学检查无明确器质性病变。",
            "强迫症状": "指反复出现的、不必要的、但难以控制的思维或行为，如反复检查、反复计数、强迫性联想等。",
            "人际关系敏感": "指在人际交往中表现出的自卑、多疑、敏感，容易感到被他人冷落、误解或排斥。",
            "抑郁": "指持续的情绪低落、兴趣减退、自责自罪、睡眠食欲紊乱等症状，常伴随精力下降、注意力不集中。",
            "焦虑": "指无明确对象的紧张、担忧、恐惧，伴随心慌、出汗、坐立不安等自主神经功能紊乱症状。",
            "敌对": "指对他人的敌意、易激惹、攻击倾向，表现为易怒、爱争论、摔东西甚至冲动伤人的想法或行为。",
            "恐怖": "指对特定场景或事物的非理性恐惧，如怕空旷场所、怕社交、怕特定动物，常伴随回避行为。",
            "偏执": "指偏执性思维，表现为多疑、固执、总认为他人有恶意、存在被害妄想或关系妄想的倾向。",
            "精神病性": "指接近精神病的症状，如幻觉、妄想、思维混乱、行为怪异等，提示可能存在严重的心理异常。"
        };

        // 新增：分因子得分区间分析与建议库
        const factorAnalysisAdvice = {
            "躯体化": {
                "1-1.9": "身体状态良好，无明显躯体不适症状，建议保持规律作息和适度运动。",
                "2-2.9": "存在轻微躯体不适，可能与近期压力或作息不规律有关，建议调整心态、保证充足睡眠。",
                "3-5": "躯体不适症状较明显，可能是心理压力的躯体化表现，建议优先排查器质性病变，同时关注情绪调节。"
            },
            "强迫症状": {
                "1-1.9": "无明显强迫思维或行为，思维灵活度较好，建议继续保持开放的心态。",
                "2-2.9": "存在轻微强迫倾向，如偶尔反复检查，一般不影响生活，建议通过转移注意力缓解。",
                "3-5": "强迫症状较突出，可能影响日常效率，建议减少过度关注，必要时寻求心理疏导。"
            },
            "人际关系敏感": {
                "1-1.9": "人际交往状态良好，能轻松应对社交场景，建议继续保持真诚沟通的方式。",
                "2-2.9": "社交中存在轻微敏感，偶尔会在意他人评价，建议多关注自身感受，减少自我否定。",
                "3-5": "人际关系敏感较明显，容易感到被排斥或误解，建议学习建立清晰的人际边界，提升自信心。"
            },
            "抑郁": {
                "1-1.9": "情绪状态稳定，无明显低落表现，建议保持积极的社交和兴趣爱好。",
                "2-2.9": "存在轻微情绪低落，可能与近期事件相关，建议多与亲友倾诉，参与愉悦的活动。",
                "3-5": "抑郁症状较明显，伴随兴趣减退、精力下降等表现，建议及时寻求专业心理咨询或医疗帮助。"
            },
            "焦虑": {
                "1-1.9": "情绪平和，无明显焦虑感，建议保持规律的生活节奏和放松习惯。",
                "2-2.9": "存在轻微焦虑情绪，如偶尔紧张担忧，建议通过深呼吸、冥想等方式缓解。",
                "3-5": "焦虑症状较突出，伴随心慌、坐立不安等表现，建议学习情绪管理技巧，必要时寻求专业帮助。"
            },
            "敌对": {
                "1-1.9": "情绪稳定，待人友善，无明显敌对倾向，建议继续保持包容的心态。",
                "2-2.9": "存在轻微易怒或指责倾向，建议遇事先冷静，减少冲动性表达。",
                "3-5": "敌对情绪较明显，容易与人发生冲突，建议探索情绪背后的需求，学习非暴力沟通方式。"
            },
            "恐怖": {
                "1-1.9": "无明显恐惧症状，能正常应对各类场景，建议保持勇敢尝试新事物的心态。",
                "2-2.9": "对特定场景存在轻微恐惧，如怕人多场合，建议逐步尝试接触，避免过度回避。",
                "3-5": "恐怖症状较明显，回避行为影响生活，建议通过系统脱敏法逐步改善，必要时寻求专业指导。"
            },
            "偏执": {
                "1-1.9": "思维客观理性，无明显偏执倾向，建议继续保持开放的认知模式。",
                "2-2.9": "存在轻微多疑，偶尔会过度解读他人行为，建议多与他人沟通核实，减少主观臆断。",
                "3-5": "偏执思维较突出，容易产生被害或关系妄想，建议及时寻求专业心理评估和干预。"
            },
            "精神病性": {
                "1-1.9": "无明显精神病性症状，认知和行为正常，建议保持健康的生活方式。",
                "2-2.9": "存在轻微异常思维，如偶尔奇怪念头，一般不影响生活，建议多关注现实生活，减少过度空想。",
                "3-5": "精神病性症状较明显，伴随幻觉、妄想等表现，建议立即寻求精神科专业诊断和治疗。"
            }
        };

        // 动态生成题目
        const questionContainer = document.getElementById("questionContainer");
        scl90Questions.forEach(question => {
            const questionDiv = document.createElement("div");
            questionDiv.className = "question";
            questionDiv.innerHTML = `
                <p>${question.id}. ${question.text}</p>
                <div class="options">
                    <input type="radio" name="q${question.id}" id="q${question.id}_1" value="1" required>
                    <label for="q${question.id}_1">1 没有</label>
                    <input type="radio" name="q${question.id}" id="q${question.id}_2" value="2">
                    <label for="q${question.id}_2">2 很轻</label>
                    <input type="radio" name="q${question.id}" id="q${question.id}_3" value="3">
                    <label for="q${question.id}_3">3 中等</label>
                    <input type="radio" name="q${question.id}" id="q${question.id}_4" value="4">
                    <label for="q${question.id}_4">4 偏重</label>
                    <input type="radio" name="q${question.id}" id="q${question.id}_5" value="5">
                    <label for="q${question.id}_5">5 严重</label>
                </div>
            `;
            questionContainer.appendChild(questionDiv);
        });

        // 打开术语弹窗
        function openModal(term) {
            document.getElementById("modalTitle").textContent = term;
            document.getElementById("modalDesc").textContent = termExplain[term];
            document.getElementById("termModal").style.display = "block";
        }

        // 关闭术语弹窗
        function closeModal() {
            document.getElementById("termModal").style.display = "none";
        }

        // 点击空白处关闭弹窗
        window.onclick = function(event) {
            const modal = document.getElementById("termModal");
            if (event.target === modal) {
                closeModal();
            }
        }

        // 计算结果 + 新增详细分析
        function calculateResult() {
            // 初始化因子得分
            const factorScores = {
                "躯体化": 0,
                "强迫症状": 0,
                "人际关系敏感": 0,
                "抑郁": 0,
                "焦虑": 0,
                "敌对": 0,
                "恐怖": 0,
                "偏执": 0,
                "精神病性": 0,
                "睡眠障碍": 0
            };

            // 统计各因子得分
            try {
                scl90Questions.forEach(question => {
                    const selectedValue = document.querySelector(`input[name="q${question.id}"]:checked`).value;
                    factorScores[question.factor] += parseInt(selectedValue);
                });
            } catch (e) {
                alert("请完成所有题目后再提交！");
                return;
            }

            // 计算因子分（因子分 = 因子总分 / 因子题目数）
            const factorAvgScores = {};
            for (const factor in factorScores) {
                factorAvgScores[factor] = (factorScores[factor] / factorConfig[factor]).toFixed(2);
            }

            // 显示基础结果表格
            const resultTableBody = document.getElementById("resultTableBody");
            resultTableBody.innerHTML = "";
            const resultDesc = document.getElementById("resultDesc");
            let totalAvg = 0;
            let factorCount = 0;

            for (const factor in factorAvgScores) {
                if (factor === "睡眠障碍") continue; 
                factorCount++;
                totalAvg += parseFloat(factorAvgScores[factor]);

                const tr = document.createElement("tr");
                let resultText = "正常";
                if (parseFloat(factorAvgScores[factor]) >= 3) {
                    resultText = "<strong>需关注</strong>";
                }
                tr.innerHTML = `
                    <td><span class="factor-name" onclick="openModal('${factor}')">${factor}</span></td>
                    <td>${factorAvgScores[factor]}</td>
                    <td>${resultText}</td>
                `;
                resultTableBody.appendChild(tr);
            }

            // 计算总均分
            totalAvg = (totalAvg / factorCount).toFixed(2);
            let totalDesc = `本次测评总均分为 ${totalAvg}。`;
            if (totalAvg < 2) {
                totalDesc += " 你的心理健康状况良好，各方面症状表现不明显。";
            } else if (totalAvg >= 2 && totalAvg < 3) {
                totalDesc += " 你的心理健康状况基本正常，部分因子可能存在轻微症状，可适当自我调节。";
            } else {
                totalDesc += " <strong>你的心理健康状况需重点关注，部分因子症状较明显，建议寻求专业心理咨询帮助。</strong>";
            }
            resultDesc.innerHTML = totalDesc;

            // 新增：生成详细分因子分析
            const detailedAnalysis = document.getElementById("detailedAnalysis");
            detailedAnalysis.innerHTML = "";
            for (const factor in factorAvgScores) {
                if (factor === "睡眠障碍") continue;
                const score = parseFloat(factorAvgScores[factor]);
                let scoreRange = "";
                let advice = "";

                // 判断得分区间
                if (score >= 1 && score < 2) {
                    scoreRange = "1-1.9";
                } else if (score >= 2 && score < 3) {
                    scoreRange = "2-2.9";
                } else {
                    scoreRange = "3-5";
                }

                // 获取对应建议
                advice = factorAnalysisAdvice[factor][scoreRange];

                // 生成分析DOM
                const factorDiv = document.createElement("div");
                factorDiv.className = "factor-analysis";
                factorDiv.innerHTML = `
                    <h4>${factor}（得分：${score}）</h4>
                    <p>${advice}</p>
                    <p class="suggestion">核心建议：${advice.includes("专业") ? "及时寻求专业帮助是关键" : "自我调节+规律生活可有效改善"}</p>
                `;
                detailedAnalysis.appendChild(factorDiv);
            }

            // 显示结果区域和导出按钮
            document.getElementById("resultSection").style.display = "block";
            document.getElementById("exportBtn").style.display = "block";
            window.scrollTo({ top: document.getElementById("resultSection").offsetTop, behavior: "smooth" });
        }

        // 导出PDF报告
        function exportPDF() {
            const { jsPDF } = window.jspdf;
            const doc = new jsPDF("p", "mm", "a4");
            const resultSection = document.getElementById("resultSection");

            html2canvas(resultSection).then(canvas => {
                const imgData = canvas.toDataURL("image/png");
                const imgWidth = 210;
                const imgHeight = canvas.height * imgWidth / canvas.width;
                doc.addImage(imgData, "PNG", 0, 0, imgWidth, imgHeight);
                doc.save("SCL-90测评报告_" + new Date().toLocaleDateString() + ".pdf");
            });
        }
    </script>
</body>
</html>
