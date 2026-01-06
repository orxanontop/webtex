/* =========================================================
   Bütün Bloklar – 1 faylda
   (Blok-1 HTML/CSS, Blok-2 JS əsaslar, Blok-3 funksiyalar,
    Blok-4 dövrlər/şərtlər, Blok-5 1-N arası tapşırıqlar)
   ========================================================= */

// ---------------------------------------------------------
// BLOK 1  –  HTML  &  CSS  (nümunə/snippets)
// ---------------------------------------------------------
/*
1) HTML teqləri, format
<p><strong>Qalın</strong> və <em>maili</em> mətn.</p>

2) Şərh və siyahı
<!-- şərh -->
<ul><li>Çay</li><li>Kofe</li></ul>

3) Cədvəl və şəkil
<table border="1"><tr><td>A</td><td>B</td></tr></table>
<img src="photo.jpg" alt="şəkil" width="100">

4) Başlıq, abzas, yerində keçid
<h2 id="top">Yuxarı</h2>
<a href="#top">Yuxarı qayıt</a>

5) CSS – 3 üsul
<!-- sətirdaxili -->
<p style="color:red;">Qırmızı</p>
<!-- daxili -->
<style> p.daxili{color:blue;} </style>
<!-- xarici -->
<link rel="stylesheet" href="style.css">

6) Rəng üsulları
.rgb{color:rgb(255,0,0);}
.hex{color:#00ff00;}
.hsl{color:hsl(240,100%,50%);}

7) Background
.box{
  background-image:url("bg.jpg");
  background-color:#eee;
  background-repeat:no-repeat;
  background-position:center;
  background-attachment:fixed;
}

8) Şrift, Google Fonts
@import url('https://fonts.googleapis.com/css2?family=Roboto&display=swap');
body{font-family:'Roboto',sans-serif;}

9) Sadə selektorlar
p{margin:10px;}
.txt{color:green;}
#head{font-size:2rem;}

10) Kombinatorlar
div p{color:red;}        /* descendant */
div > p{color:blue;}     /* child */
h1 + p{margin-top:0;}    /* adjacent */
h1 ~ p{color:gray;}      /* general sibling */

11) Atribut selektorları
input[type="text"]{border:1px solid #000;}
a[href^="https"]{color:green;}

12) display:block vs inline
div{display:block;}
span{display:inline;background:yellow;}

13-15) Box-model
.box{margin:20px; padding:15px; border:2px solid #000;}

16) text-align
.center{text-align:center;}

17) text-transform / decoration
.upper{text-transform:uppercase; text-decoration:underline;}

18) font-size
body{font-size:16px;}

19) Responsiv cədvəl
table{width:100%;border-collapse:collapse;}
@media(max-width:600px){
  table,thead,tbody,th,td,tr{display:block;}
}

20) display
.dn{display:none;}
.di{display:inline;}
.db{display:block;}

21) position
.static{position:static;}
.relative{position:relative;top:5px;}
.absolute{position:absolute;top:0;right:0;}
.fixed{position:fixed;bottom:0;left:0;}

22) overflow
.auto{overflow:auto;}
.hidden{overflow:hidden;}
.scroll{overflow:scroll;}

23) float
.fl{float:left;}
.fr{float:right;}
.clear{clear:both;}

24) Flexbox
.flex{
  display:flex;
  justify-content:center;
  align-items:center;
  gap:10px;
}
*/

// ---------------------------------------------------------
// BLOK 2  –  JavaScript  əsasları
// ---------------------------------------------------------
// 1) Qoşulma
// <script> DAXİLİ </script>
// <script src="main.js"></script>  XARİCİ

// 2) Output
// document.body.innerHTML = "HTML";
// document.write("write");
// window.alert("alert");
// console.log("console");

// 3) Dəyişənlər
let a = 5;
var b = 10;
const c = 15;

// 4) let/var/const fərqi qısaca:
// var – function-scope, hoisting
// let – block-scope, yox
// const – block-scope + yenidən mənimsətmə yox

// 5) Mənimsətmə / hesab
let x = 10;
x += 5;   // 15
x *= 2;   // 30

// 6) Data tipləri
// number, string, boolean, undefined, null, object, symbol, bigint

// 7) Lokal vs qlobal
let global = 1;
function test(){
  let local = 2;   // yalnız funksiya daxilində
}

// 8) Obyekt
const person = {
  name: "Ali",
  age: 25,
  greet(){ return "Salam " + this.name; }
};

// 9) String metodları
"salam".toUpperCase();   // SALAM
"salam".charAt(0);       // s
"salam".indexOf("a");    // 1
"salam".slice(1,3);      // al

// 10) Number metodları
(3.14159).toFixed(2);     // "3.14"
Number("123");            // 123
parseInt("10px",10);      // 10
parseFloat("2.5em");      // 2.5

// 11) Massiv & üsulları
const arr = [2,4,6];
arr.push(8);        // sona
arr.pop();          // sonuncunu sil
arr.shift();        // başdan sil
arr.unshift(1);     // başa əlavə

// 12) Çeşidləmə
[5,2,9].sort((a,b)=>a-b);   // [2,5,9]

// 13) forEach, map, filter
// a.forEach(v => console.log(v));
// const b = a.map(v => v*2);        // [2,4,6]  ->  [4,8,12]
// const c = a.filter(v => v>1);     // [2,4,6]

// 14) reduce, every, some
// a.reduce((s,v)=>s+v,0);           // 6
// [2,4,6].every(v => v%2===0);      // true
// [1,2,3].some(v => v>2);           // true

// 15) Date
const d = new Date();
console.log(d.getFullYear());

// 16) Şərt (ternary)
const status = age >= 18 ? "yetkin" : "yetkin deyil";

// 17) for
for(let i=0;i<5;i++) console.log(i);

// 18) while
let iw = 0;
while(iw<5){ console.log(iw); iw++; }

// 19) Set & Map
const s = new Set([1,2,2,3]);        // {1,2,3}
const m = new Map([["a",1],["b",2]]);

// 20) Tip çevirmə
String(123);     // "123"
Number("45");    // 45
!!5;             // true

// 21) Requlyar ifadə
const re = /\d+/g;
"abc123def".match(re);   // ["123"]

// 22) try/catch
try{
  unknown();
}catch(err){
  console.log("Xəta:", err.message);
}

// 23) this
const obj = {
  val: 10,
  show(){ console.log(this.val); }
};
obj.show(); // 10

// 24) Klass + miras
class Animal{
  constructor(name){ this.name = name; }
  speak(){ console.log(this.name + " səs verdi"); }
}
class Dog extends Animal{
  speak(){ console.log(this.name + " hürür"); }
}
const rex = new Dog("Rex");
rex.speak(); // Rex hürür

// 25) DOM
const p = document.createElement("p");
p.textContent = "Yeni paraqraf";
document.body.appendChild(p);

// ---------------------------------------------------------
// BLOK 3  –  Funksiya tapşırıqları
// ---------------------------------------------------------
// 1) Üçbucağın 3-cü tərəfinin maksimum tam ədədi
const maxThirdSide = (a, b) => a + b - 1;

// 2) Yaşı günə çevir
const ageToDays = age => age * 365;

// 3) İki sətirin uzunluğu bərabərdir?
const comp = (s1, s2) => s1.length === s2.length;

// 4) İki ədədi massiv et
const makePair = (a, b) => [a, b];

// 5) Soyad, Ad formatı
const concatName = (first, last) => `${last}, ${first}`;

// 6) Massivi tərs çevir
const reverse = arr => [...arr].reverse();

// 7) Radian → dərəcə
const radToDeg = rad => rad * 180 / Math.PI;

// 8) Boş string?
const isEmpty = str => str === "";

// 9) Kvadrat tənlik kökü
const quadratic = (a, b, c) => {
  const d = b*b - 4*a*c;
  if (d < 0) return null;
  return [(-b + Math.sqrt(d))/(2*a), (-b - Math.sqrt(d))/(2*a)];
};

// 10) 3 dəfə ədəd istə, müsbət yoxla
function checkThreePositive(){
  for (let i = 0; i < 3; i++){
    const n = Number(prompt("Ədəd daxil et:"));
    console.log(n > 0 ? "müsbət" : "mənfi və ya sıfır");
  }
}

// 11) Bütün tək ikirəqəmli ədədlərin cəmi
const sumOddTwoDigit = () =>
  Array.from({length:90},(_,i)=>i+10)
       .filter(x=>x%2)
       .reduce((a,b)=>a+b,0);
// console.log(sumOddTwoDigit()); // 2025

// 12) Ədəddən faiz
const percent = () => {
  const num = Number(prompt("Ədəd:"));
  const p   = Number(prompt("Faiz:"));
  console.log(num * p / 100);
};

// 13) İkirəqəmli ədədi 7 artıraraq üçrəqəmli et
const toThreeDigit = () => {
  let n = Number(prompt("İkirəqəmli ədəd:"));
  while (n < 100) n += 7;
  console.log(n);
};

// 14) Sətri tərs çevir
const reverseStr = () => {
  const s = prompt("Sətir:");
  console.log([...s].reverse().join(""));
};

// 15) Massiv elementlərinin kvadratı
const squares = arr => arr.map(x => x * x);

// 16) İki ədəd və operator
const calculator = (a, b, op) => {
  switch(op){
    case '+': return a + b;
    case '-': return a - b;
    case '*': return a * b;
    case '/': return a / b;
    default: return NaN;
  }
};

// 17) Faktorial (rekursiv)
const factorial = n => n ? n * factorial(n-1) : 1;

// 18) 3-rəqəmli ədədin rəqəmləri hasili
const productDigits3 = n => {
  const [a,b,c] = String(n).split('').map(Number);
  return a*b*c;
};

// 19) 3-rəqəmli ədədin rəqəmləri kvadratları cəmi
const sumSqDigits3 = n =>
  String(n).split('').reduce((acc,d)=> acc + d*d, 0);

// 20) 5 ədəddən ən kiçiyi
const minOf5 = (...nums) => Math.min(...nums);

// 21) Kvadratdır?
const isSquare = n => Number.isInteger(Math.sqrt(n));

// 22) Kvadrat kökü tamdır?
const isPerfectSqrt = n => Number.isInteger(Math.sqrt(n));

// 23) Polindrom
const isPalindrome = n => {
  const s = String(n);
  return s === [...s].reverse().join('');
};

// ---------------------------------------------------------
// BLOK 4  –  for / while / şərtlər
// ---------------------------------------------------------
// 1-2) 50-100 cəm (for)
const sum50_100_for = () => { let s=0,i=50; for(;i<=100;i++) s+=i; return s; };
// 3-4) 50-100 cəm (while)
const sum50_100_while = () => { let s=0,i=50; while(i<=100) s+=i++; return s; };
// 5-6) 10-25 cəm (while)
const sum10_25 = () => { let s=0,i=10; while(i<=25) s+=i++; return s; };
// 7-8) 10-20 cüt ədədlər (continue)
const sumEven10_20 = () => { let s=0,i; for(i=10;i<=20;i++){if(i%2) continue; s+=i;} return s; };
// 9-10) 3-ə bölünmə
const div3 = n => n % 3 === 0;
// 11-12) İki ədəddən böyük olanı
const max2 = (a,b) => a > b ? a : b;
// 13-14) 10 dəfə Salam dünya (while)
let cnt=0; while(cnt++<10) console.log("Salam dünya");
// 15-16) 1-100 cüt cəm
const sumEven1_100 = () => { let s=0,i; for(i=2;i<=100;i+=2) s+=i; return s; };
// 17) 55-ə qədər tək ədədlər
for(let i=1;i<=55;i+=2) console.log(i);

// ---------------------------------------------------------
// BLOK 5  –  1-N aralığında müxtəlif tapşırıqlar
// ---------------------------------------------------------
// 1-2) 3 ədəddən ən böyük
const max3 = (a,b,c) => Math.max(a,b,c);

// 3-4) 1-50 cəm
const sum1_50 = () => { let s=0,i=1; for(;i<=50;i++) s+=i; return s; };

// 5-6) 1-60 cüt ədədlər
const even1_60 = () => Array.from({length:60},(_,i)=>i+1).filter(x=>x%2===0);

// 7-8) 1-70 tək ədədlər
const odd1_70  = () => Array.from({length:70},(_,i)=>i+1).filter(x=>x%2);

// 9-10) 1-80 cüt kvadrat
const evenSq1_80 = () => Array.from({length:80},(_,i)=>i+1).filter(x=>x%2===0).map(x=>x*x);

// 11-12) 1-90 tək kvadrat
const oddSq1_90  = () => Array.from({length:90},(_,i)=>i+1).filter(x=>x%2).map(x=>x*x);

// 13-14) 1-100 cüt kub
const evenCube1_100 = () => Array.from({length:100},(_,i)=>i+1).filter(x=>x%2===0).map(x=>x**3);

// 15) 1-160 tək kvadratlar cəmi
const sumOddSq1_160 = () => { let s=0,i; for(i=1;i<=160;i++) if(i%2) s+=i*i; return s; };

// 16) 1-180 8-ə bölünənlər
const div8_1_180  = () => Array.from({length:180},(_,i)=>i+1).filter(x=>x%8===0);

// 17) 1-200 9-a bölünənlər
const div9_1_200  = () => Array.from({length:200},(_,i)=>i+1).filter(x=>x%9===0);

// 18) 1-250 7-yə bölünənlər
const div7_1_250  = () => Array.from({length:250},(_,i)=>i+1).filter(x=>x%7===0);

// 19) Ədədin rəqəmləri massivi
const digits = n => String(n).split('').map(Number);

// 20) 4-rəqəmli rəqəmləri cəmi
const sumDigits4 = n => String(n).split('').reduce((a,b)=>+a + +b, 0);

// 21) 3-rəqəmli hasil
const product3 = n => { const [a,b,c]=String(n).split('').map(Number); return a*b*c; };

// 22) 3-rəqəmli kvadratlar cəmi
const sumSq3 = n => String(n).split('').reduce((acc,d)=> acc + d*d, 0);

// 23) Faktorial proqramı (4!)
let n=prompt("Ədəd:"), f=1;
for(let i=2;i<=n;i++) f*=i;
console.log("Faktorial:",f);

// 24) Polindrom proqramı
const np = prompt("Ədəd:");
console.log(np === [...np].reverse().join('') ? "Polindrom" : "Polindrom deyil");
