<!DOCTYPE html>

<html lang="en">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Universal SGPA Calculator</title>

<style>

* {

  box-sizing: border-box;

  margin: 0;

  padding: 0;

}

body {

  font-family: Arial, sans-serif;

  background: #f1f5ff;

  padding: 20px;

  color: #172554;

}

.container {

  max-width: 750px;

  margin: 20px auto;

  background: white;

  padding: 28px;

  border-radius: 22px;

  box-shadow: 0 10px 35px rgba(30,64,175,0.10);

}

.header {

  text-align: center;

  margin-bottom: 28px;

}

.header h1 {

  font-size: 30px;

  color: #2457d6;

  margin-bottom: 8px;

}

.header p {

  color: #64748b;

  font-size: 14px;

}

.info {

  background: #eff6ff;

  padding: 14px;

  border-radius: 12px;

  font-size: 13px;

  color: #1e40af;

  margin-bottom: 22px;

  line-height: 1.6;

}

.settings {

  display: flex;

  align-items: center;

  gap: 12px;

  margin-bottom: 20px;

}

.settings label {

  font-size: 14px;

  font-weight: bold;

}

.settings input {

  width: 90px;

  padding: 10px;

  border: 1px solid #cbd5e1;

  border-radius: 8px;

}

.subject-heading,

.subject-row {

  display: grid;

  grid-template-columns: 1.5fr 1fr 1fr 42px;

  gap: 10px;

  align-items: center;

}

.subject-heading {

  font-size: 13px;

  font-weight: bold;

  color: #64748b;

  margin-bottom: 10px;

}

.subject-row {

  margin-bottom: 12px;

}

.subject-row input {

  min-width: 0;

  width: 100%;

  padding: 12px 9px;

  border: 1px solid #dbe3f0;

  border-radius: 9px;

  outline: none;

  font-size: 14px;

}

.subject-row input:focus,

.settings input:focus {

  border-color: #3b82f6;

  box-shadow: 0 0 0 2px #dbeafe;

}

.remove-btn {

  background: #fee2e2;

  color: #dc2626;

  border: none;

  border-radius: 9px;

  height: 40px;

  cursor: pointer;

  font-size: 20px;

}

button {

  cursor: pointer;

  font-weight: bold;

  border: none;

  border-radius: 10px;

  padding: 13px 16px;

  font-size: 14px;

}

.add-btn {

  background: #e0eaff;

  color: #2457d6;

  width: 100%;

  margin: 8px 0 18px;

}

.calculate-btn {

  background: #2457d6;

  color: white;

  width: 100%;

  font-size: 16px;

  padding: 15px;

}

.reset-btn {

  background: #f1f5f9;

  color: #475569;

  width: 100%;

  margin-top: 10px;

}

button:hover {

  opacity: 0.88;

}

.result {

  display: none;

  text-align: center;

  background: linear-gradient(135deg,#2457d6,#6389f5);

  color: white;

  padding: 25px;

  border-radius: 16px;

  margin-top: 22px;

}

.result small {

  font-size: 13px;

  opacity: 0.9;

}

.result h2 {

  font-size: 44px;

  margin: 8px 0;

}

.result p {

  font-size: 13px;

}

.message {

  color: #dc2626;

  font-size: 13px;

  margin: 10px 0;

  display: none;

}

.footer {

  text-align: center;

  color: #94a3b8;

  font-size: 12px;

  margin-top: 22px;

}

@media(max-width: 500px) {

  body {

    padding: 10px;

  }

  .container {

    padding: 18px 13px;

    margin: 8px auto;

  }

  .header h1 {

    font-size: 25px;

  }

  .subject-heading,

  .subject-row {

    grid-template-columns: 1.25fr 0.85fr 0.85fr 34px;

    gap: 5px;

  }

  .subject-heading {

    font-size: 10px;

  }

  .subject-row input {

    padding: 10px 5px;

    font-size: 12px;

  }

  .remove-btn {

    height: 36px;

  }

}

</style>

</head>

<body>

<div class="container">

  <div class="header">

    <h1>SGPA Calculator</h1>

    <p>Universal Semester Grade Point Average Calculator</p>

  </div>

  <div class="info">

    Enter your subject grade points and credits.

    Your SGPA will be calculated automatically

    using the weighted average formula.

  </div>

  <div class="settings">

    <label for="maxGrade">Maximum Grade Point:</label>

    <input type="number" id="maxGrade"

           value="10" min="1" max="100" step="any">

  </div>

  <div class="subject-heading">

    <span>Subject</span>

    <span>Grade Point</span>

    <span>Credits</span>

    <span></span>

  </div>

  <div id="subjects"></div>

  <p class="message" id="error"></p>

  <button class="add-btn" type="button" id="addBtn">

    + Add Subject

  </button>

  <button class="calculate-btn" type="button" id="calculateBtn">

    Calculate SGPA

  </button>

  <button class="reset-btn" type="button" id="resetBtn">

    Reset Calculator

  </button>

  <div class="result" id="result" aria-live="polite">

    <small>YOUR SEMESTER SGPA</small>

    <h2 id="sgpa">0.00</h2>

    <p id="totalCredits">Total Credits: 0</p>

  </div>

  <div class="footer">

    Universal SGPA Calculator | Calculate Your Results

  </div>

</div>

<script>

const subjects = document.getElementById("subjects");

const result = document.getElementById("result");

const error = document.getElementById("error");

function addSubject() {

  const row = document.createElement("div");

  row.className = "subject-row";

  const name = document.createElement("input");

  name.type = "text";

  name.placeholder = "Subject";

  name.setAttribute("aria-label", "Subject name");

  const grade = document.createElement("input");

  grade.type = "number";

  grade.placeholder = "0-10";

  grade.min = "0";

  grade.step = "any";

  grade.className = "grade";

  grade.setAttribute("aria-label", "Grade point");

  const credit = document.createElement("input");

  credit.type = "number";

  credit.placeholder = "Credits";

  credit.min = "0";

  credit.step = "any";

  credit.className = "credit";

  credit.setAttribute("aria-label", "Subject credits");

  const remove = document.createElement("button");

  remove.type = "button";

  remove.className = "remove-btn";

  remove.textContent = "×";

  remove.setAttribute("aria-label", "Remove subject");

  remove.addEventListener("click", () => {

    row.remove();

    clearResult();

  });

  row.append(name, grade, credit, remove);

  subjects.appendChild(row);

}

function clearResult() {

  result.style.display = "none";

  error.style.display = "none";

}

function calculateSGPA() {

  clearResult();

  const maxGrade = Number(

    document.getElementById("maxGrade").value

  );

  if (!Number.isFinite(maxGrade) || maxGrade <= 0) {

    showError("Enter a valid maximum grade point.");

    return;

  }

  const rows = subjects.querySelectorAll(".subject-row");

  if (rows.length === 0) {

    showError("Please add at least one subject.");

    return;

  }

  let weightedTotal = 0;

  let totalCredits = 0;

  for (let i = 0; i < rows.length; i++) {

    const name = rows[i].querySelector('input[type="text"]').value.trim();

    const gradeInput = rows[i].querySelector(".grade");

    const creditInput = rows[i].querySelector(".credit");

    const grade = Number(gradeInput.value);

    const credit = Number(creditInput.value);

    if (

      !name ||

      gradeInput.value.trim() === "" ||

      creditInput.value.trim() === "" ||

      !Number.isFinite(grade) ||

      !Number.isFinite(credit) ||

      grade < 0 ||

      grade > maxGrade ||

      credit <= 0

    ) {

      showError(

        "Please enter a subject name, valid grade point (0 to " +

        maxGrade + ") and credits greater than zero for every subject."

      );

      return;

    }

    weightedTotal += grade * credit;

    totalCredits += credit;

  }

  const sgpa = weightedTotal / totalCredits;

  document.getElementById("sgpa").textContent =

    sgpa.toFixed(2);

  document.getElementById("totalCredits").textContent =

    "Total Credits: " + totalCredits;

  result.style.display = "block";

}

function showError(message) {

  error.textContent = message;

  error.style.display = "block";

}

function resetCalculator() {

  subjects.innerHTML = "";

  document.getElementById("maxGrade").value = "10";

  clearResult();

  addSubject();

}

document.getElementById("addBtn")

  .addEventListener("click", addSubject);

document.getElementById("calculateBtn")

  .addEventListener("click", calculateSGPA);

document.getElementById("resetBtn")

  .addEventListener("click", resetCalculator);

// Start with one subject

addSubject();

</script>

</body>

</html>
