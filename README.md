Here's everything in that clean, compact style — all sections:

---

# 🟥 HTML (FULL COMPLETE)

```html
<!DOCTYPE html>
<html>
<head>
<title style="color:red;">My First Page</title>
</head>
<body>

<!-- HEADINGS -->
<h1>Heading 1</h1>
<h2>Heading 2</h2>

<!-- TEXT FORMATTING -->
<p><b>Bold</b> <i>Italic</i> <u>Underline</u></p>

<!-- SUBSCRIPT / SUPERSCRIPT -->
<p>H<sub>2</sub>SO<sub>4</sub> &nbsp; x<sup>2</sup>+y<sup>2</sup>+2x<sup>2</sup>y<sup>2</sup></p>

<!-- LISTS -->
<ol>
  <li>Item 1</li>
  <li>Item 2</li>
  <li>Item 3</li>
</ol>
<ul>
  <li>Apple</li>
  <li>Banana</li>
  <li>Mango</li>
</ul>
<ol type="A" start="12"><!-- starts from L -->
  <li>First</li>
</ol>

<!-- HYPERLINK -->
<a href="https://google.com" target="_blank">Visit Google</a>

<!-- IMAGES -->
<img src="img.jpg" alt="Normal" width="300"><br>
<img src="img.jpg" alt="Small" width="100"><br>
<a href="https://google.com"><img src="img.jpg" alt="Clickable" width="150"></a>

<!-- HORIZONTAL LINE -->
<hr>

<!-- ABBREVIATION -->
<p>Submit by today <abbr title="End of Day">EOD</abbr></p>

<!-- FORMULA -->
<p>H<sub>2</sub>SO<sub>4</sub> &nbsp;&nbsp; x<sup>2</sup>+y<sup>2</sup>+2x<sup>2</sup>y<sup>2</sup></p>

<!-- TABLE -->
<table border="1">
  <caption>My Information Table</caption>
  <tr><th>Name</th><th>Subject</th><th>Age</th></tr>
  <tr><td>John</td><td>Math</td><td>20</td></tr>
</table>

<!-- TABLE WITH COLSPAN/ROWSPAN -->
<table border="1">
  <tr><th>Name</th><th colspan="2">Subjects</th></tr>
  <tr><td>James</td><td>English</td><td>Science</td></tr>
</table>

<!-- NESTED TABLE (Online Order style) -->
<table border="1">
  <tr><th>Description</th><th>Qty</th><th>Price</th><th>Note</th></tr>
  <tr>
    <td>Email Account</td><td>10</td><td>$9.90</td>
    <td>
      <table border="1">
        <tr><td>Mailbox</td><td>10GB</td></tr>
        <tr><td>POP3</td><td>Yes</td></tr>
      </table>
    </td>
  </tr>
</table>

<!-- FORM -->
<form onsubmit="return validateForm()">
  <input type="text" id="name" placeholder="Full Name"><br>
  <input type="email" id="email" placeholder="Email"><br>
  <input type="password" id="password" placeholder="Password"><br>
  <input type="number" id="age" placeholder="Age"><br>
  <textarea id="feedback" placeholder="Feedback"></textarea><br>

  <!-- RADIO -->
  <input type="radio" name="rating" value="Excellent"> Excellent
  <input type="radio" name="rating" value="Good"> Good
  <input type="radio" name="rating" value="Average"> Average<br>

  <!-- CHECKBOX -->
  <input type="checkbox" name="skill" value="HTML"> HTML
  <input type="checkbox" name="skill" value="CSS" checked> CSS<br>

  <!-- DROPDOWN -->
  <select id="exp">
    <option>Fresher</option>
    <option>1-3 years</option>
    <option>3-5 years</option>
    <option>5-10 years</option>
    <option>10+ years</option>
  </select><br>

  <!-- DATE / FILE -->
  <input type="date"><br>
  <input type="file"><br>

  <button type="submit">Submit</button>
  <button type="reset">Reset</button>
</form>

<!-- IFRAME (modern frames) -->
<iframe src="content.html" name="mainFrame" width="600" height="400"></iframe>
<a href="page1.html" target="mainFrame">Page 1</a>

<!-- FRAMESET (old style - no body tag when using this) -->
<!--
<frameset cols="30%,70%">
  <frame src="nav.html" name="sidebar">
  <frame src="main.html" name="content">
</frameset>
-->

<!-- SCROLLING TEXT -->
<marquee>Form Submitted Successfully!</marquee>

<!-- AUTHOR + DATE -->
<hr>
<address>Author: John | Modified: <script>document.write(document.lastModified)</script></address>

</body>
</html>
```

---

# 🟥 CSS (FULL COMPLETE)

```html
<style>
/* BODY */
body {
  background: linear-gradient(to right, gray, lightgray);
  font-family: Arial;
  margin: 0;
  padding: 0;
}

/* HEADER */
header {
  height: 100px;
  background: cyan;
  color: white;
  text-align: center;
  font-size: 50px;
  padding-top: 20px;
}

/* NAV MENU */
nav {
  width: 100%;
  height: 40px;
  background: orange;
  display: flex;
}
nav a {
  background: green;
  color: white;
  padding: 10px 20px;
  text-transform: uppercase;
  font-size: 16px;
  border-radius: 5px;
  text-decoration: none;
}
nav a:hover {
  background: lightgreen;
  box-shadow: 2px 2px 5px black;
}

/* CONTENT AREA */
.content {
  height: 500px;
  background: pink;
  margin-top: 5px;
  padding-top: 50px;
}

/* CENTERED FORM BOX */
.box {
  width: 350px;
  margin: 80px auto;
  background: white;
  padding: 30px;
  border-radius: 12px;
  box-shadow: 5px 5px 15px gray;
  border: 2px solid gray;
}

/* INPUT / SELECT */
input, select, textarea {
  width: 100%;
  padding: 8px;
  margin: 6px 0;
  box-sizing: border-box;
}

/* BUTTON */
button {
  background: green;
  color: white;
  padding: 10px 20px;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  width: 100%;
}
button:hover {
  background: darkgreen;
}

/* LIST STYLING */
ul {
  background: cyan;
  width: 200px;
  font-size: 16px;
  list-style-type: "* ";
  text-align: left;
}
li {
  background: lightskyblue;
  color: rgba(255,0,0,0.89);
  padding: 20px;
  border-bottom: 5px solid #e709149f;
  margin: 10px;
}
li:hover {
  background: lightgreen;
  box-shadow: 2px 2px 5px black;
}

/* TABLE */
table { border-collapse: collapse; }
th { background: darkblue; color: white; }
tr:nth-child(even) { background: lightgray; }
tr:hover { background: orange; }

/* 4 SECTIONS DIFFERENT COLORS */
.section1 { background: black; color: white; padding: 10px; }
.section2 { background: gray; color: white; padding: 10px; }
.section3 { background: white; color: black; border: 2px solid black; padding: 10px; }
.section4 { background: lightgray; font-style: italic; padding: 10px; }

/* THREE COLORED BOXES */
.red-box   { width:100px; height:100px; background:red;    border:3px dotted black; }
.yellow-box{ width:100px; height:100px; background:yellow; border:3px dotted black; }
.green-box { width:100px; height:100px; background:green;  border:3px dotted black; }

/* CALCULATOR LAYOUT */
.calc {
  width: 300px;
  background: gray;
  border: 3px solid gray;
  padding: 15px;
  border-radius: 8px;
}
.calc input[type="text"] {
  width: 100%;
  background: white;
  font-size: 24px;
  padding: 10px;
  margin-bottom: 10px;
}
.calc button {
  width: 22%;
  background: green;
  color: white;
  font-size: 18px;
  margin: 3px;
  padding: 12px;
  border: none;
  border-radius: 4px;
}
.calc button:hover { background: darkgreen; }
</style>
```

---

# 🟨 JAVASCRIPT (FULL COMPLETE)

```javascript
// ---- FORM VALIDATION ----
function validateForm(){
  let name=document.getElementById("name").value;
  let email=document.getElementById("email").value;
  let password=document.getElementById("password").value;
  let confirm=document.getElementById("confirm").value;
  let phone=document.getElementById("phone").value;
  let age=document.getElementById("age").value;
  let feedback=document.getElementById("feedback").value;

  if(name==""){ alert("Name required"); return false; }
  if(!/^[a-zA-Z]{3,}$/.test(name)){ alert("Name: letters only, min 3"); return false; }
  if(!email.includes("@")||!email.includes(".")){ alert("Invalid email"); return false; }
  if(password.length<6){ alert("Password min 6 chars"); return false; }
  if(password!==confirm){ alert("Passwords don't match"); return false; }
  if(!/^\d{10}$/.test(phone)){ alert("Phone must be 10 digits"); return false; }
  if(isNaN(age)||age<18){ alert("Age must be >= 18"); return false; }
  if(feedback==""){ alert("Feedback required"); return false; }

  let rating=document.querySelector('input[name="rating"]:checked');
  if(!rating){ alert("Select a rating"); return false; }

  alert("Form submitted successfully!");
  return true;
}

// ---- INCOME TAX CALCULATOR ----
function calcTax(){
  let sal=parseFloat(document.getElementById("salary").value);
  let tax=0;
  if(sal<=500000) tax=0;
  else if(sal<=1000000) tax=(sal-500000)*0.10;
  else tax=500000*0.10+(sal-1000000)*0.20;
  let net=sal-tax;
  document.getElementById("result").innerHTML=
    "Gross: "+sal+" | Tax: "+tax+" | Net: "+net;
}

// ---- HRA + TOTAL SALARY ----
function calcSalary(){
  let basic=parseFloat(document.getElementById("basic").value);
  let hra=basic>20000 ? basic*0.05 : basic*0.04;
  let total=basic+hra;
  document.getElementById("result").innerHTML="Total Salary: "+total;
}

// ---- SUM, LARGEST, SMALLEST of 5 numbers ----
let nums=[10,3,7,25,6];
let sum=nums.reduce((a,b)=>a+b,0);
let max=Math.max(...nums);
let min=Math.min(...nums);
console.log("Sum:"+sum+" Max:"+max+" Min:"+min);

// ---- REVERSE A NUMBER ----
function reverseNum(n){
  return parseInt(n.toString().split('').reverse().join(''));
}
console.log(reverseNum(12345)); // 54321

// ---- FACTORIAL ----
function factorial(n){
  let f=1;
  for(let i=1;i<=n;i++) f*=i;
  return f;
}

// ---- PRIME NUMBERS IN INTERVAL ----
function isPrime(n){
  if(n<2) return false;
  for(let i=2;i<=Math.sqrt(n);i++) if(n%i==0) return false;
  return true;
}
function printPrimes(start,end){
  for(let i=start;i<=end;i++) if(isPrime(i)) console.log(i);
}

// ---- SWITCH CASE CALCULATOR ----
function calculate(){
  let a=parseFloat(document.getElementById("n1").value);
  let b=parseFloat(document.getElementById("n2").value);
  let op=document.getElementById("op").value;
  let res;
  switch(op){
    case '+': res=a+b; break;
    case '-': res=a-b; break;
    case '*': res=a*b; break;
    case '/': res=a/b; break;
    default: res="Invalid";
  }
  document.getElementById("result").innerHTML="Result: "+res;
}

// ---- INCREMENT/DECREMENT COUNTER ----
let count=0;
function increment(){ count++; document.getElementById("counter").innerHTML=count; }
function decrement(){ count--; document.getElementById("counter").innerHTML=count; }
```

---

# 🟩 ANGULARJS (FULL COMPLETE)

```html
<!DOCTYPE html>
<html ng-app="myApp">
<head>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.8.2/angular.min.js"></script>
</head>
<body ng-controller="myCtrl">

<!-- ng-init: variables, array, object -->
<div ng-init="a=10; b=20;
              arr=[1,2,3,4,5,6];
              person={name:'Dev', age:20, city:'Delhi'}">

  <!-- ARITHMETIC -->
  <p>Add: {{a+b}}</p>
  <p>Sub: {{a-b}}</p>
  <p>Mul: {{a*b}}</p>
  <p>Div: {{a/b}}</p>
  <p>5th element: {{arr[4]}}</p>
  <p>Name: {{person.name}} Age: {{person.age}} City: {{person.city}}</p>

  <!-- ng-model INPUT -->
  <input type="text" ng-model="username">
  <p>Hello {{username}}</p>

  <!-- ng-repeat ARRAY LIST -->
  <ul>
    <li ng-repeat="x in arr">{{x}}</li>
  </ul>

  <!-- SEARCH FILTER -->
  <input type="text" ng-model="searchText" placeholder="Search...">

  <!-- TABLE + filter + orderBy -->
  <table border="1">
    <tr><th ng-click="sortBy='name'">Name</th>
        <th ng-click="sortBy='dept'">Dept</th>
        <th>Exp</th></tr>
    <tr ng-repeat="x in employees | filter:searchText | orderBy:'name'">
      <td>{{x.name}}</td>
      <td>{{x.dept}}</td>
      <td>{{x.exp}}</td>
    </tr>
  </table>

  <!-- MARKS LIST -->
  <ul>
    <li ng-repeat="m in marks">{{m.subject}}: {{m.score}}</li>
  </ul>
</div>

<!-- FORM VALIDATION -->
<form name="myForm">
  First Name: <input type="text" name="fname" ng-model="u.fname" required>
  <span ng-show="myForm.fname.$touched && myForm.fname.$invalid">Required</span><br>

  Last Name: <input type="text" name="lname" ng-model="u.lname" required>
  <span ng-show="myForm.lname.$touched && myForm.lname.$invalid">Required</span><br>

  Email: <input type="email" name="email" ng-model="u.email" required>
  <span ng-show="myForm.email.$touched && myForm.email.$invalid">Invalid email</span><br>

  Password: <input type="password" name="pwd" ng-model="u.pwd" required ng-minlength="8" ng-pattern="/(?=.*[0-9])/">
  <span ng-show="myForm.pwd.$touched && myForm.pwd.$invalid">Min 8 chars, must have a number</span><br>

  Mobile: <input type="text" name="mob" ng-model="u.mob" ng-pattern="/^[0-9]{10}$/">
  <span ng-show="myForm.mob.$invalid && myForm.mob.$touched">10 digits only</span><br>

  Age: <input type="number" name="age" ng-model="u.age" required min="18">
  <span ng-show="myForm.age.$touched && myForm.age.$invalid">Must be >= 18</span><br>

  <button type="submit" ng-disabled="myForm.$invalid">Submit</button>
  <p>Form is {{myForm.$valid ? 'VALID ✅' : 'INVALID ❌'}}</p>
</form>

<!-- TWO-WAY BINDING REGISTRATION + TABLE DISPLAY -->
<div ng-show="submitted">
  <table border="1">
    <tr><th>Name</th><th>Age</th><th>Courses</th></tr>
    <tr><td>{{u.fname}}</td><td>{{u.age}}</td><td>{{u.courses}}</td></tr>
  </table>
</div>

<!-- PRODUCT ORDER TABLE -->
<table border="1">
  <tr><th>Food</th><th>Price</th><th>Qty</th></tr>
  <tr ng-repeat="p in products">
    <td>{{p.name}}</td>
    <td>{{p.price}}</td>
    <td><input type="number" ng-model="p.qty"></td>
  </tr>
</table>
<button ng-click="placeOrder()">Place Order</button>
<h3>Total: {{total}}</h3>

<script>
var app=angular.module("myApp",[]);

// SERVICE
app.service("ShapeService",function(){
  this.circleArea=function(r){ return (Math.PI*r*r).toFixed(2); };
  this.rectArea=function(l,w){ return l*w; };
  this.square=function(n){ return n*n; };
  this.factorial=function(n){ return n<=1?1:n*this.factorial(n-1); };
});

// CONTROLLER
app.controller("myCtrl",function($scope,ShapeService){
  // Employee data
  $scope.employees=[
    {name:"Dev",dept:"IT",exp:2},
    {name:"Rahul",dept:"HR",exp:4},
    {name:"Aman",dept:"Finance",exp:3},
    {name:"Priya",dept:"IT",exp:5}
  ];
  // Marks
  $scope.marks=[
    {subject:"Math",score:85},
    {subject:"Science",score:90},
    {subject:"English",score:78},
    {subject:"Hindi",score:72},
    {subject:"History",score:88},
    {subject:"Computer",score:95}
  ];
  // Movies with genre filter
  $scope.movies=[
    {title:"Avengers",genre:"Action",year:2019},
    {title:"Inception",genre:"Sci-Fi",year:2010},
    {title:"Titanic",genre:"Romance",year:1997}
  ];
  // Products
  $scope.products=[
    {name:"Pizza",price:100,qty:1},
    {name:"Pasta",price:150,qty:1},
    {name:"Bread",price:170,qty:1},
    {name:"Sandwich",price:200,qty:1},
    {name:"Ice Cream",price:250,qty:1}
  ];
  $scope.total=0;
  $scope.placeOrder=function(){
    $scope.total=$scope.products.reduce((s,p)=>s+p.price*p.qty,0);
  };
  // Service usage
  $scope.circleArea=ShapeService.circleArea(5);
  $scope.rectArea=ShapeService.rectArea(4,6);
  // Submit
  $scope.submitted=false;
  $scope.submit=function(){ $scope.submitted=true; };
});

// SEPARATE CONTROLLERS
app.controller("CircleCtrl",function($scope,ShapeService){
  $scope.radius=5;
  $scope.area=ShapeService.circleArea($scope.radius);
});
app.controller("RectCtrl",function($scope,ShapeService){
  $scope.l=4; $scope.w=6;
  $scope.area=ShapeService.rectArea($scope.l,$scope.w);
});
app.controller("SquareCtrl",function($scope,ShapeService){
  $scope.n=4;
  $scope.square=ShapeService.square($scope.n);
});
app.controller("FactCtrl",function($scope,ShapeService){
  $scope.n=5;
  $scope.factorial=ShapeService.factorial($scope.n);
});
</script>
</body>
</html>
```

---

# 🟦 NODE.JS (FULL COMPLETE)

```javascript
const http=require('http');
const fs=require('fs');
const mysql=require('mysql2');

// ---- HTTP SERVER ----
http.createServer((req,res)=>{
  res.writeHead(200,{'Content-Type':'text/html'});
  res.write('<h1>Welcome to Node JS Server</h1>');
  res.end();
}).listen(3000,()=>console.log("Server: http://localhost:3000"));

// ---- CREATE FILE ----
fs.writeFile("Sample.txt","Welcome to Node JS server",(err)=>{
  if(err) throw err;
  console.log("File created");
});

// ---- READ FILE + DISPLAY IN BROWSER ----
http.createServer((req,res)=>{
  fs.readFile("Sample.txt","utf8",(err,data)=>{
    res.writeHead(200,{'Content-Type':'text/html'});
    if(err) res.write("File not found");
    else res.write(data);
    res.end();
  });
}).listen(3000);

// ---- USER DEFINED MODULE: rectangle.js ----
// rectangle.js
function area(l,w){ return l*w; }
function perimeter(l,w){ return 2*(l+w); }
module.exports={area,perimeter};

// app.js
const rect=require('./rectangle');
console.log("Area:",rect.area(5,3));
console.log("Perimeter:",rect.perimeter(5,3));

// ---- NODE + MYSQL ----
const con=mysql.createConnection({
  host:"localhost",
  user:"root",
  password:"",
  database:"Supermart"
});
con.connect((err)=>{ if(err) throw err; console.log("Connected!"); });

// CREATE DB
con.query("CREATE DATABASE IF NOT EXISTS Supermart",(err)=>{ if(err) throw err; });

// CREATE TABLE
con.query(`CREATE TABLE IF NOT EXISTS product(
  id INT AUTO_INCREMENT PRIMARY KEY,
  item_name VARCHAR(100),
  quantity INT,
  price FLOAT
)`,(err)=>{ if(err) throw err; console.log("Table created"); });

// INSERT
let sql="INSERT INTO product (item_name,quantity,price) VALUES ?";
let values=[['Apple',10,50.0],['Banana',20,20.0]];
con.query(sql,[values],(err,res)=>{
  if(err) throw err;
  console.log("Inserted:",res.affectedRows);
});

// SELECT
con.query("SELECT * FROM product",(err,res)=>{
  if(err) throw err;
  console.log(res);
});
```

---

# 🟪 MySQL (FULL COMPLETE)

```sql
-- CREATE DATABASE
CREATE DATABASE Supermart;
USE Supermart;

-- PRODUCT TABLE
CREATE TABLE product(
  id INT AUTO_INCREMENT PRIMARY KEY,
  item_name VARCHAR(100),
  quantity INT,
  price FLOAT
);

-- EMPLOYEE TABLE
CREATE TABLE employee(
  Eid INT PRIMARY KEY,
  Ename VARCHAR(50),
  Designation VARCHAR(50),
  Salary FLOAT
);

-- PRODUCTS TABLE (ProductDB)
CREATE DATABASE ProductDB;
USE ProductDB;
CREATE TABLE products(
  ProductID INT AUTO_INCREMENT PRIMARY KEY,
  ProductName VARCHAR(100),
  Category VARCHAR(50),
  Price FLOAT,
  Stock INT
);

-- INSERT
INSERT INTO product VALUES(1,'Apple',10,50.0);
INSERT INTO product VALUES(2,'Banana',20,20.0);

INSERT INTO employee VALUES(1,'Alice','Manager',70000);
INSERT INTO employee VALUES(2,'Bob','Developer',50000);
INSERT INTO employee VALUES(3,'Carol','Designer',45000);
INSERT INTO employee VALUES(4,'Dave','Tester',40000);
INSERT INTO employee VALUES(5,'Eve','HR',38000);

INSERT INTO products VALUES(1,'Laptop','Electronics',45000,10);
INSERT INTO products VALUES(2,'Mouse','Accessories',500,50);
INSERT INTO products VALUES(3,'Keyboard','Accessories',800,30);
INSERT INTO products VALUES(4,'Monitor','Electronics',12000,15);
INSERT INTO products VALUES(5,'Headphones','Electronics',2000,25);

-- SELECT
SELECT * FROM product;
SELECT * FROM employee;
SELECT * FROM products;
```

---

That's every type of question from all 4 papers — compact and copy-ready!
