# Electricity_bill.html
<!DOCTYPE html>
<html>
<head>
    <title>Electricity Bill Calculator</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f0f8ff;
        }
        .container {
            width: 420px;
            margin: 50px auto;
            background: blue;
            padding: 20px;
            border-radius: 6px;

        }

        h2 {
            text-align: center;
        }

        input {
            width: 100%;
            padding: 8px;
            margin: 6px 0;
        }

        button {
            width: 100%;
            padding: 10px;
            background-color: pink;
            color: green;
            border:none;
            cursor: pointer;
        }

        .bill {
            margin-top: 15px;
            background: violet;
            padding: 10px;
            font-weight: blod;
        }
    </style>
</head>

<body>

<div class="container">
    <h1 style="text-align: center;">APCPDCL</h1>
    <h2>Electricity Bill calculator</h2>

    <lable>Consumer Name:</lable>
    <input type="text" id="name">

    <lable>Units Consumed:</lable>
    <input type="number" id="units">

    <button onclick="calculateBill()">Calculate Bill</button>

    <div class="bill" id="bill"></div>
</div>

<script>
    function calculateBill() {
        var name = document.getElementById("name").value;
        var units = Number(document.getElementById("units").value);

        if (name === "" || units <= 0) {
            alert("Please enter details");
            return;
        }

        var amount = 0;

        if (units <= 100) {
            amount = units * 1.5;
        } else if (units <= 200) {
            amount = (100 * 1.5) + ((units - 100 )* 2.5);
        } else {
            amount = (100 * 1.5) + (100 * 2.5) + ((units - 200) * 4);
        }

        document.getElementById("bill").innerHTML =    
            "Consumer: " + name + "<br>" +
            "Units: " + units + "<br>" +
            "Total Bill Amount: ₹" + amount;
        }
</script>
</body>
</html>
