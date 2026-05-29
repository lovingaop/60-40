<!DOCTYPE html>  
<html lang="th">  
<head>  
<meta charset="UTF-8" />  
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>  
<title>เครื่องคิดเลขสิทธิ 60:40</title>  
<style>  
    body{  
        font-family: "Segoe UI", sans-serif;  
        background:#f3f6ff;  
        display:flex;  
        justify-content:center;  
        align-items:center;  
        height:100vh;  
        margin:0;  
    }  
  
    .card{  
        background:white;  
        width:360px;  
        padding:30px;  
        border-radius:24px;  
        box-shadow:0 10px 30px rgba(0,0,0,0.1);  
    }  
  
    h1{  
        text-align:center;  
        color:#304ffe;  
        margin-bottom:25px;  
    }  
  
    .input-group{  
        margin-bottom:20px;  
    }  
  
    label{  
        display:block;  
        margin-bottom:8px;  
        font-weight:bold;  
        color:#333;  
    }  
  
    input{  
        width:100%;  
        padding:14px;  
        border-radius:12px;  
        border:1px solid #ccc;  
        font-size:18px;  
        box-sizing:border-box;  
    }  
  
    .result{  
        margin-top:25px;  
        background:#eef2ff;  
        padding:20px;  
        border-radius:18px;  
    }  
  
    .result-item{  
        display:flex;  
        justify-content:space-between;  
        margin:12px 0;  
        font-size:18px;  
    }  
  
    .gov{  
        color:#1b5e20;  
        font-weight:bold;  
    }  
  
    .user{  
        color:#c62828;  
        font-weight:bold;  
    }  
  
    .total{  
        color:#0d47a1;  
        font-weight:bold;  
    }  
</style>  
</head>  
<body>  
  
<div class="card">  
    <h1>💳 เครื่องคิดเลข 60:40</h1>  
  
    <div class="input-group">  
        <label>กรอกยอดซื้อทั้งหมด (บาท)</label>  
        <input type="number" id="amount" placeholder="เช่น 1000" oninput="calculate()">  
    </div>  
  
    <div class="result">  
        <div class="result-item">  
            <span class="total">ยอดซื้อ</span>  
            <span id="total">0 บาท</span>  
        </div>  
  
        <div class="result-item">  
            <span class="gov">รัฐบาลช่วย 60%</span>  
            <span id="gov">0 บาท</span>  
        </div>  
  
        <div class="result-item">  
            <span class="user">ประชาชนจ่าย 40%</span>  
            <span id="user">0 บาท</span>  
        </div>  
    </div>  
</div>  
  
<script>  
function calculate() {  
    let amount = parseFloat(document.getElementById('amount').value) || 0;  
  
    let gov = amount * 0.6;  
    let user = amount * 0.4;  
  
    document.getElementById('total').innerText =  
        amount.toLocaleString('th-TH', {maximumFractionDigits:2}) + ' บาท';  
  
    document.getElementById('gov').innerText =  
        gov.toLocaleString('th-TH', {maximumFractionDigits:2}) + ' บาท';  
  
    document.getElementById('user').innerText =  
        user.toLocaleString('th-TH', {maximumFractionDigits:2}) + ' บาท';  
}  
</script>  
  
</body>  
</html>  
