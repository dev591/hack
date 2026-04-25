# hack


Got you 👍 — you want ALL important code (HTML + CSS + JS + Angular + Node) in normal format (not JSON) in one place so you can revise fast.
Here’s your FINAL ALL-IN-ONE REVISION FILE 🔥

⸻

🟥 1. HTML + CSS + JS (FORM + VALIDATION + DESIGN)
<!DOCTYPE html>
<html>
<head>
<style>

body {
  background: linear-gradient(gray, lightgray);
  font-family: Arial;
}

.box {
  width: 300px;
  margin: 100px auto;
  background: white;
  padding: 20px;
  border-radius: 10px;
  box-shadow: 5px 5px 15px rgba(0,0,0,0.3);
}

input, select {
  width: 100%;
  padding: 8px;
  margin: 5px 0;
}

button {
  background: green;
  color: white;
  padding: 10px;
  border: none;
}

button:hover {
  background: darkgreen;
}

</style>
</head>

<body>

<div class="box">

<form onsubmit="return validateForm()">

Name:
<input type="text" id="name">

Email:
<input type="text" id="email">

Password:
<input type="password" id="password">

<button type="submit">Submit</button>

</form>

</div>

<script>
function validateForm(){

let name = document.getElementById("name").value;
let email = document.getElementById("email").value;
let password = document.getElementById("password").value;

if(name==""){
  alert("Name required");
  return false;
}

if(!email.includes("@") || !email.includes(".")){
  alert("Invalid email");
  return false;
}

if(password.length < 6){
  alert("Password too short");
  return false;
}

return true;
}
</script>

</body>
</html>

⸻

🟩 2. ANGULAR (ALL CONCEPTS)
<!DOCTYPE html>
<html ng-app="myapp">

<body ng-controller="myctrl">

<div ng-init="
a=10; b=20;
arr=[1,2,3,4,5,6];
person={name:'Dev', age:19, city:'Hyderabad'};
">

<h2>Operations</h2>
<p>{{a+b}}</p>

<input type="text" ng-model="name">
<p>Hello {{name}}</p>

<ul>
  <li ng-repeat="x in arr">{{x}}</li>
</ul>

<input type="text" ng-model="searchText">

<table border="1">
<tr>
<th>Name</th>
<th>Dept</th>
<th>Exp</th>
</tr>

<tr ng-repeat="x in employees | filter:searchText | orderBy:'name'">
<td>{{x.name}}</td>
<td>{{x.department}}</td>
<td>{{x.exp}}</td>
</tr>

</table>

</div>

<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.2/angular.min.js"></script>

<script>
var app = angular.module("myapp", []);

app.controller("myctrl", function($scope){

$scope.employees = [
  {name:"Dev", department:"IT", exp:2},
  {name:"Rahul", department:"HR", exp:4},
  {name:"Aman", department:"Finance", exp:3}
];

});
</script>

</body>
</html>

⸻

🟦 3. NODE.JS (SERVER + FILE)
const http = require('http');
const fs = require('fs');

// create file
fs.writeFile("data.txt","Hello World",(err)=>{
  if(err) throw err;
});

// create server
http.createServer((req,res)=>{

fs.readFile("data.txt","utf8",(err,data)=>{
  if(err) throw err;

  res.write(data);
  res.end();
});

}).listen(3000);

console.log("Server running on http://localhost:3000");

⸻

🟨 4. JS LOGIC (IMPORTANT QUESTIONS)
// Reverse number
let num = 123;
let rev = 0;

while(num > 0){
  let rem = num % 10;
  rev = rev * 10 + rem;
  num = Math.floor(num / 10);
}
console.log(rev);

// Factorial
let n = 5;
let fact = 1;

for(let i=1;i<=n;i++){
  fact *= i;
}
console.log(fact);

⸻

💀 FINAL SUMMARY
This covers:
✔ HTML form ✔ CSS styling + hover + box ✔ JS validation ✔ Angular (ng-init, ng-model, ng-repeat, filter, orderBy) ✔ Node server + file ✔ Logic questions
👉 = 100% syllabus covered

⸻

😈 FINAL ADVICE
👉 Revise THIS once → you’re ready 👉 Practice writing without seeing

⸻

😈 Quick check
If Angular not working, first check:
👉 ng-app OR script link?
