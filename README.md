🟩 SECTION: ANGULARJS (FULL COMPLETE – ALL PYQ TYPES)

<!DOCTYPE html>
<html ng-app="myApp">
<body ng-controller="myCtrl">
<!-- 🔹 ng-init -->
<div ng-init="
a=10; b=20;
arr=[1,2,3,4,5,6];
person={name:'Dev', age:20, city:'Delhi'};
">
<h2>Arithmetic</h2>
<p>Add: {{a + b}}</p>
<p>Sub: {{a - b}}</p>
<p>Mul: {{a * b}}</p>
<p>Div: {{a / b}}</p>
<!-- 🔹 ng-model -->
<h2>Input</h2>
<input type="text" ng-model="username">
<p>Hello {{username}}</p>
<!-- 🔹 Array Display -->
<h2>Array List</h2>
<ul>
  <li ng-repeat="x in arr">{{x}}</li>
</ul>
<!-- 🔹 Object Display -->
<h2>Object</h2>
<p>Name: {{person.name}}</p>
<p>Age: {{person.age}}</p>
<p>City: {{person.city}}</p>
<!-- 🔹 Filter -->
<h2>Search</h2>
<input type="text" ng-model="searchText">
<!-- 🔹 Table + ng-repeat + filter + orderBy -->
<table border="1">
<tr>
<th>Name</th>
<th>Department</th>
<th>Experience</th>
</tr>
<tr ng-repeat="x in employees | filter:searchText | orderBy:'name'">
<td>{{x.name}}</td>
<td>{{x.department}}</td>
<td>{{x.exp}}</td>
</tr>
</table>
</div>
<!-- 🔹 FORM VALIDATION -->
<h2>Form Validation</h2>
<form name="myForm">
Name:
<input type="text" name="name" ng-model="name" required>
<span ng-show="myForm.name.$touched && myForm.name.$invalid">
  Required
</span>
<br><br>
Email:
<input type="email" name="email" ng-model="email" required>
<span ng-show="myForm.email.$touched && myForm.email.$invalid">
  Invalid Email
</span>
<br><br>
<button ng-disabled="myForm.$invalid">Submit</button>
</form>
<!-- 🔹 Angular CDN -->
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.2/angular.min.js"></script>
<!-- 🔹 Controller -->
<script>
var app = angular.module("myApp", []);
app.controller("myCtrl", function($scope){
  // Employee data
  $scope.employees = [
    {name:"Dev", department:"IT", exp:2},
    {name:"Rahul", department:"HR", exp:4},
    {name:"Aman", department:"Finance", exp:3},
    {name:"Priya", department:"IT", exp:5}
  ];
});
</script>
</body>
</html>


🟥 SECTION: HTML + CSS (FULL COMPLETE)

<!DOCTYPE html>
<html>
<head>
<style>
body {
  background: linear-gradient(gray, lightgray);
  font-family: Arial;
}
/* box */
.box {
  width: 300px;
  margin: 100px auto;
  padding: 20px;
  background: white;
  border-radius: 10px;
  box-shadow: 5px 5px 10px gray;
}
/* input */
input, select {
  width: 100%;
  padding: 8px;
  margin: 5px 0;
}
/* button */
button {
  background: green;
  color: white;
  padding: 10px;
  border: none;
}
button:hover {
  background: darkgreen;
}
/* list */
li {
  background: lightskyblue;
  margin: 10px;
  padding: 10px;
}
li:hover {
  background: yellow;
}
/* table */
table {
  border-collapse: collapse;
}
tr:nth-child(even){
  background: lightgray;
}
tr:hover{
  background: orange;
}
</style>
</head>
<body>
<div class="box">
<form>
Name: <input type="text"><br>
Email: <input type="email"><br>
Gender:
<input type="radio">Male
<input type="radio">Female<br>
Hobbies:
<input type="checkbox">Sports
<input type="checkbox">Music<br>
<select>
<option>IT</option>
<option>HR</option>
</select><br>
<button>Submit</button>
</form>
</div>
<!-- LIST -->
<ul>
<li>Book 1</li>
<li>Book 2</li>
<li>Book 3</li>
</ul>
<!-- TABLE -->
<table border="1">
<tr>
<th>Name</th><th>Age</th>
</tr>
<tr>
<td>Dev</td><td>19</td>
</tr>
<tr>
<td>Rahul</td><td>20</td>
</tr>
</table>
</body>
</html>

⸻

🟨 SECTION: JAVASCRIPT (FULL COMPLETE)

// VALIDATION
function validateForm(){
let name=document.getElementById("name").value;
let email=document.getElementById("email").value;
let password=document.getElementById("password").value;
if(name==""){alert("Name required");return false;}
if(!email.includes("@") || !email.includes(".")){alert("Invalid email");return false;}
if(password.length<6){alert("Password too short");return false;}
return true;
}
// REVERSE
let num=123, rev=0;
while(num>0){
  let rem=num%10;
  rev=rev*10+rem;
  num=Math.floor(num/10);
}
console.log(rev);
// FACTORIAL
let n=5, fact=1;
for(let i=1;i<=n;i++){
  fact*=i;
}
console.log(fact);
// LARGEST
let a=10,b=20,c=5;
if(a>b && a>c) console.log("A largest");
else if(b>c) console.log("B largest");
else console.log("C largest");

⸻

🟦 SECTION: NODE.JS (FULL COMPLETE)

const http = require('http');
const fs = require('fs');
// CREATE FILE
fs.writeFile("data.txt","Hello World",(err)=>{
  if(err) throw err;
  console.log("File created");
});
// READ + SERVER
http.createServer((req,res)=>{
fs.readFile("data.txt","utf8",(err,data)=>{
  if(err) throw err;
  res.write(data);
  res.end();
});
}).listen(3000);
console.log("Server running on http://localhost:3000");

⸻

🟪 SECTION: MYSQL (FULL COMPLETE)

-- DATABASE
CREATE DATABASE test;
USE test;
-- TABLE
CREATE TABLE users(
  id INT PRIMARY KEY,
  name VARCHAR(50),
  age INT
);
-- INSERT
INSERT INTO users VALUES(1,'Dev',20);
INSERT INTO users VALUES(2,'Rahul',21);
-- SELECT
SELECT * FROM users;

⸻

🟪 NODE + MYSQL CONNECTION

const mysql = require('mysql2');
const connection = mysql.createConnection({
  host:"localhost",
  user:"root",
  password:"yourpassword",
  database:"test"
});
connection.connect((err)=>{
  if(err) throw err;
  console.log("Connected");
});
// CREATE TABLE
connection.query(
"CREATE TABLE IF NOT EXISTS users(id INT, name VARCHAR(50))",
(err)=>{
  if(err) throw err;
  console.log("Table created");
});

