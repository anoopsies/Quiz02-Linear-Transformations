# Quiz02-Linear-Transformations
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Linear Transformations Quiz</title>
  <script src="https://polyfill.io/v3/polyfill.min.js?features=es6"></script>
  <script id="MathJax-script" async
    src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js">
  </script>
  <style>
    body { font-family: Arial, sans-serif; margin: 20px; background: #f4f6f9; }
    h1 { text-align: center; }
    .question { margin: 15px 0; padding: 15px; background: white; border-radius: 8px; box-shadow: 0 2px 4px rgba(0,0,0,0.1); }
    button { padding: 10px 20px; font-size: 16px; margin-top: 20px; cursor: pointer; }
    #result { margin-top: 20px; font-weight: bold; font-size: 18px; }
  </style>
</head>
<body>
  <h1>Click the correct/best option(Quiz by AnoopSV)</h1>
  <form id="quizForm">

    <div class="question">
      <p>1. A linear transformation \(T:\mathbb{R}^2 \to \mathbb{R}^2\) defined by \(T(x,y) = (2x,3y)\) has:</p>
      <input type="radio" name="q1" value="a"> a) Kernel = \(\{(0,0)\}\), Image = \(\mathbb{R}^2\)<br>
      <input type="radio" name="q1" value="b"> b) Kernel = whole \(\mathbb{R}^2\)<br>
      <input type="radio" name="q1" value="c"> c) 1-dimensional image<br>
      <input type="radio" name="q1" value="d"> d) 1-dimensional Kernel<br>
    </div>

    <div class="question">
      <p>2. If \(T_1, T_2\) are linear transformations on \(\mathbb{R}^2\), then their sum \(T_1+T_2\):</p>
      <input type="radio" name="q2" value="a"> a) Need not be linear<br>
      <input type="radio" name="q2" value="b"> b) Is always linear<br>
      <input type="radio" name="q2" value="c"> c) Is linear only if both are scalar multiples<br>
      <input type="radio" name="q2" value="d"> d) None of these<br>
    </div>

    <div class="question">
      <p>3. The transformation \(T: P_2[x] \to P_2[x]\) defined by \(T(p(x)) = x p(x)\):</p>
      <input type="radio" name="q3" value="a"> a) is a Non-linear function<br>
      <input type="radio" name="q3" value="b"> b) is a Linear tansformation<br>
      <input type="radio" name="q3" value="c"> c) Not defined<br>
      <input type="radio" name="q3" value="d"> d) is the integral map<br>
    </div>

    <div class="question">
      <p>4. For the map \(T:\mathbb{R}^3 \to \mathbb{R}^3\), \(T(x,y,z) = (x+y, 0, 0)\), the nullity is:</p>
      <input type="radio" name="q4" value="a"> a) 0<br>
      <input type="radio" name="q4" value="b"> b) 1<br>
      <input type="radio" name="q4" value="c"> c) 2<br>
      <input type="radio" name="q4" value="d"> d) 3<br>
    </div>

    <div class="question">
      <p>5. For the same transformation in Q4, the rank is:</p>
      <input type="radio" name="q5" value="a"> a) 0<br>
      <input type="radio" name="q5" value="b"> b) 1<br>
      <input type="radio" name="q5" value="c"> c) 2<br>
      <input type="radio" name="q5" value="d"> d) 3<br>
    </div>

    <div class="question">
      <p>6. The Rank–Nullity Theorem states: for a linear transformation \(T:V \to W\),</p>
      <input type="radio" name="q6" value="a"> a) \(\dim V = \text{rank}(T) + \text{nullity}(T)\)<br>
      <input type="radio" name="q6" value="b"> b) \(\dim W = \text{rank}(T) + \text{nullity}(T)\)<br>
      <input type="radio" name="q6" value="c"> c) \(\dim V = \text{rank}(T) - \text{nullity}(T)\)<br>
      <input type="radio" name="q6" value="d"> d) None of these<br>
    </div>

    <div class="question">
      <p>7. The transformation \(T:\mathbb{R}^2 \to \mathbb{R}^2\), given by \(T(x,y)=(y,x)\), is:</p>
      <input type="radio" name="q7" value="a"> a) Projection on x axis<br>
      <input type="radio" name="q7" value="b"> b) Reflection across line \(y=x\)<br>
      <input type="radio" name="q7" value="c"> c) Rotation<br>
      <input type="radio" name="q7" value="d"> d) identity map<br>
    </div>

    <div class="question">
      <p>8. The kernel of the zero transformation on \(\mathbb{R}^2\) is:</p>
      <input type="radio" name="q8" value="a"> a) \(\{0\}\)<br>
      <input type="radio" name="q8" value="b"> b) \(\mathbb{R}^2\)<br>
      <input type="radio" name="q8" value="c"> c) 1-dimensional<br>
      <input type="radio" name="q8" value="d"> d) None of these<br>
    </div>

    <div class="question">
      <p>9. If \(T:\mathbb{R}^2 \to \mathbb{R}^2\) is represented by the matrix 
      \(\begin{bmatrix}1 & 0 \\ 0 & 0\end{bmatrix}\), then:</p>
      <input type="radio" name="q9" value="a"> a) Rank = 0, Nullity = 2<br>
      <input type="radio" name="q9" value="b"> b) Rank = 1, Nullity = 1<br>
      <input type="radio" name="q9" value="c"> c) Rank = 2, Nullity = 0<br>
      <input type="radio" name="q9" value="d"> d) None of these<br>
    </div>

    <div class="question">
      <p>10. The composition of two linear transformations is:</p>
      <input type="radio" name="q10" value="a"> a) Always linear<br>
      <input type="radio" name="q10" value="b"> b) Linear only if they commute<br>
      <input type="radio" name="q10" value="c"> c) Never linear<br>
      <input type="radio" name="q10" value="d"> d) None of these<br>
    </div>

    <button type="button" onclick="submitQuiz()">Submit Quiz</button>
  </form>
  <div id="result"></div>

  <script>
    function submitQuiz() {
      const answers = {
        q1: "a", // Kernel {0}, image R2
        q2: "b", // sum is linear
        q3: "c", // linear
        q4: "c", // nullity = 2
        q5: "b", // rank = 1
        q6: "a", // rank-nullity theorem
        q7: "b", // reflection
        q8: "b", // kernel = whole R2
        q9: "b", // rank=1, nullity=1
        q10: "a" // always linear
      };
      let score = 0;
      for (let q in answers) {
        const selected = document.querySelector(`input[name="${q}"]:checked`);
        if (selected && selected.value === answers[q]) score++;
      }
      document.getElementById("result").innerText =
        `You scored ${score} / 10`;
      MathJax.typeset();
    }
  </script>
</body>
</html>
