[web.txt](https://github.com/user-attachments/files/25800356/web.txt)
<!DOCTYPE html>
<html>
<head>
<title>Cartoonify AI</title>
<link rel="stylesheet" href="style.css">
</head>

<body>

<div class="container">

<h1>🎨 Cartoonify AI</h1>
<p>Convert your photo into cartoon style</p>

<input type="file" id="upload">

<button onclick="pay()">Convert to Cartoon ₹20</button>

<div id="result"></div>

</div>

<script src="script.js"></script>

</body>
</html>
body{
font-family: Arial;
background:#f5f5f5;
text-align:center;
}

.container{
background:white;
padding:30px;
width:350px;
margin:auto;
margin-top:100px;
border-radius:10px;
box-shadow:0 0 10px rgba(0,0,0,0.1);
}

button{
padding:10px 20px;
background:#ff5a5a;
color:white;
border:none;
border-radius:5px;
cursor:pointer;
} 
function pay(){

var options = {
    "key": "RAZORPAY_KEY",
    "amount": 2000,
    "currency": "INR",
    "name": "Cartoonify AI",
    "description": "Image Cartoon Conversion",

    handler: function () {
        convertImage()
    }
}

var rzp = new Razorpay(options);
rzp.open();
}

function convertImage(){

let file = document.getElementById("upload").files[0]

let formData = new FormData()
formData.append("image",file)

fetch("https://api.example.com/cartoon",{
method:"POST",
body:formData
})
.then(res=>res.json())
.then(data=>{
document.getElementById("result").innerHTML =
`<img src="${data.image}" width="300">`
})

}
