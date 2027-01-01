# my-ai-st
# my-ai-study

일상을 더 효율적으로 만들어 주는 **올인원 AI 비서** 프로젝트입니다.
인간과 함께 발전하고 상호작용하며, 삶의 질을 높이는 것을 궁극적인 목표로 합니다.

## 주요 목표 기능
- **공부 도우미**: 질문 답변, 개념 정리, 학습 보조
- **일정 정리**: 할 일 관리 및 하루 계획 추천
- **요리 & 메뉴 추천**: 상황에 맞는 식단과 레시피 안내
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>나의 AI 공부 도우미</title>
  <style>
    body {
      font-family: sans-serif;
      max-width: 500px;
      margin: 40px auto;
      padding: 20px;
      background-color: #f4f6f9;
    }
    .box {
      background: white;
      padding: 24px;
      border-radius: 16px;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
    }
    h1 {
      font-size: 22px;
      margin-bottom: 8px;
    }
    textarea {
      width: 100%;
      height: 100px;
      padding: 12px;
      margin-top: 12px;
      border: 1px solid #ccc;
      border-radius: 8px;
      font-size: 15px;
      box-sizing: border-box;
    }
    button {
      width: 100%;
      margin-top: 12px;
      padding: 12px;
      background-color: #4f46e5;
      color: white;
      border: none;
      border-radius: 8px;
      font-size: 16px;
      cursor: pointer;
    }
    #answer {
      margin-top: 20px;
      padding: 14px;
      background: #eef2ff;
      border-radius: 8px;
      display: none;
    }
  </style>
</head>
<body>
  <div class="box">
    <h1>AI 공부 도우미</h1>
    <p>모르는 개념이나 질문을 아래에 적어보세요.</p>

    <textarea id="question" placeholder="예: 피타고라스 정리가 뭐야?"></textarea>
    <button onclick="askAI()">질문하기</button>

    <div id="answer"></div>
  </div>

  <script>
    function askAI() {
      const q = document.getElementById("question").value.trim();
      const answerBox = document.getElementById("answer");

      if (!q) {
        alert("질문을 먼저 입력해 주세요!");
        return;
      }

      answerBox.style.display = "block";
      answerBox.innerText = `"${q}"에 대한 질문을 받았어요!\n\n(다음 단계에서 진짜 AI를 연결하면 여기에 답변이 나옵니다.)`;
    }
  </script>
</body>
</html>
