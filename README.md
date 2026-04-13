<!DOCTYPE html>
<html lang="zh-Hant">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>你有幾了解我？？</title>
    <style>
        body { font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; background-color: #f0f2f5; display: flex; justify-content: center; align-items: center; min-height: 100vh; margin: 0; }
        .card { background: white; padding: 2rem; border-radius: 15px; box-shadow: 0 4px 15px rgba(0,0,0,0.1); width: 90%; max-width: 400px; text-align: center; }
        h2 { color: #333; }
        input, select, button { width: 100%; padding: 12px; margin: 10px 0; border: 1px solid #ddd; border-radius: 8px; box-sizing: border-box; font-size: 16px; }
        button { background-color: #007bff; color: white; border: none; cursor: pointer; font-weight: bold; }
        button:hover { background-color: #0056b3; }
        .hidden { display: none; }
        .option-btn { background-color: white; color: #333; border: 1px solid #007bff; margin: 5px 0; }
        .option-btn.selected { background-color: #007bff; color: white; }
    </style>
</head>
<body>

<div class="card" id="app">
    <div id="start-page">
        <h2>你有幾了解我？？</h2>
        <input type="text" id="nickname" placeholder="輸入你嘅暱稱">
        <button onclick="startQuiz()">確認</button>
    </div>

    <div id="quiz-page" class="hidden">
        <h3 id="question-text">問題</h3>
        <div id="options-container"></div>
        <p style="font-size: 0.8rem; color: #888;">第 <span id="q-num">1</span> / 10 題</p>
    </div>

    <div id="birthday-page" class="hidden">
        <h3>你嘅生日係：</h3>
        <input type="date" id="birthday-input">
        <button onclick="checkBirthday()">提交</button>
    </div>

    <div id="result-page" class="hidden">
        <h2 id="result-msg"></h2>
    </div>
</div>

<script>
    let currentStep = 0;
    let userAnswers = [];
    const targetAnswers = ["半年多啲", "問功課", ":3", "🐍", "信", "林家謙", "shiba", "羽毛球", "stitch", "pizza"];
    
    const questions = [
        { q: "你識咗我幾耐？", a: ["半年多啲", "一年", "兩年", "兩年以上"] },
        { q: "我哋邊度識嘅？", a: ["問功課", "學校", "羽毛球", "親戚"] },
        { q: "邊一個係我哋之間對話最常用嘅emoji？", a: [":3", "👽", "🫡", "🗣️"] },
        { q: "我最驚咩動物？", a: ["🐍", "🪳", "🐭", "🦋"] },
        { q: "寫過最長嘅字係咩？", a: ["作文比賽", "信", "report", "中文notes"] },
        { q: "最鍾意嘅歌手係？", a: ["林家謙", "Tyson Yoshi", "Kiri T", "周杰倫"] },
        { q: "我嘅口頭禪係？", a: ["shiba", "頂", "diu", "師兄啊"] },
        { q: "我會揀咩運動？", a: ["羽毛球", "跑步", "乒乓波", "足球"] },
        { q: "我最鍾意嘅公仔係？", a: ["stitch", "snoopy", "蠟筆小新", "哆啦A夢"] },
        { q: "邊個唔係我嘅花名？", a: ["et", "落坑", "Doritos", "pizza"] }
    ];

    function startQuiz() {
        if(document.getElementById('nickname').value === "") return alert("入個名先啦！");
        document.getElementById('start-page').classList.add('hidden');
        document.getElementById('quiz-page').classList.remove('hidden');
        showQuestion();
    }

    function showQuestion() {
        const q = questions[currentStep];
        document.getElementById('question-text').innerText = q.q;
        document.getElementById('q-num').innerText = currentStep + 1;
        const container = document.getElementById('options-container');
        container.innerHTML = '';
        q.a.forEach(opt => {
            const btn = document.createElement('button');
            btn.innerText = opt;
            btn.className = 'option-btn';
            btn.onclick = () => nextQuestion(opt);
            container.appendChild(btn);
        });
    }

    function nextQuestion(answer) {
        userAnswers.push(answer);
        currentStep++;
        if (currentStep < 10) {
            showQuestion();
        } else {
            processResult();
        }
    }

    function processResult() {
        document.getElementById('quiz-page').classList.add('hidden');
        // 檢查 10 題答案係咪完全 match
        const isCorrect = JSON.stringify(userAnswers) === JSON.stringify(targetAnswers);
        
        if (isCorrect) {
            document.getElementById('birthday-page').classList.remove('hidden');
        } else {
            showFinalMsg("冇㗎啦，我收到你嘅答案啦！<br><br>成功浪費你嘅時間 :D");
        }
    }

    function checkBirthday() {
        const bday = document.getElementById('birthday-input').value;
        if (bday === "2011-09-02") {
            const link = "https://2025.myfriendshipquiz.com/cn/頂級友誼挑戰-2025/play/861?gad_source=1..."; 
            showFinalMsg("答啱晒！呢條係俾你嘅 Link：<br><br><a href='" + link + "'>撳我跳轉</a>");
        } else {
            showFinalMsg("冇㗎啦，我收到你嘅答案啦！<br><br>成功浪費你嘅時間 :D");
        }
    }

    function showFinalMsg(msg) {
        document.getElementById('birthday-page').classList.add('hidden');
        document.getElementById('result-page').classList.remove('hidden');
        document.getElementById('result-msg').innerHTML = msg;
    }
</script>

</body>
</html>
