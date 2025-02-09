
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Select a Pant</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            background-color: #f4f4f4;
        }
        .pant-container {
            background: white;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0, 0, 0, 0.1);
            text-align: center;
        }
        .pant-option {
            margin: 10px;
            padding: 10px;
            border: 1px solid #ccc;
            border-radius: 5px;
            background-color: white;
            cursor: pointer;
            width: 200px;
        }
        .pant-option:hover {
            background-color: #e9ecef;
        }
    </style>
</head>
<body>
    <div class="pant-container">
        <h2>Select a Pant Color</h2>
        <div class="pant-option" onclick="sendEmail('Red Pant')">Red Pant</div>
        <div class="pant-option" onclick="sendEmail('White Pant')">White Pant</div>
        <div class="pant-option" onclick="sendEmail('Black Pant')">Black Pant</div>
    </div>

    <form id="emailForm" action="https://formsubmit.co/bibek.gurung3114@gmail.com" method="POST" style="display: none;">
        <input type="hidden" name="Pant Selection" id="pantSelection">
        <input type="hidden" name="_captcha" value="false">
    </form>

    <script>
        function sendEmail(selectedPant) {
            alert("You selected: " + selectedPant);
            
            // Set the selected pant value in the form
            document.getElementById("pantSelection").value = selectedPant;

            // Submit the form to send an email
            document.getElementById("emailForm").submit();
        }
    </script>
</body>
</html>
