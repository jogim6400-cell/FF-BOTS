# FF-BOTS
Welcome TO PRINCE MODS LOWEST PRICE GUILD GLORY BOT 
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>FF Guild Glory Bot</title>
    <style>
        body { background-color: #1a1a1a; color: white; font-family: Arial; text-align: center; padding: 50px; }
        .box { border: 2px solid #ff4500; padding: 30px; display: inline-block; border-radius: 10px; }
        input { padding: 10px; margin: 10px; width: 80%; }
        button { background-color: #ff4500; color: white; padding: 10px 20px; border: none; cursor: pointer; }
    </style>
</head>
<body>
    <div class="box">
        <h2>Free Fire Glory Bot Panel</h2>
        <input type="text" id="uid" placeholder="Enter Player UID">
        <br>
        <button onclick="startBot()">Start Glory Bot</button>
    </div>
</body>
</html>
import requests
import time

def start_glory_bot(uid):
    url = "https://api.freefire.garena.com/some_endpoint" # Ye dummy URL hai
    headers = {
        "Authorization": "Aapka_Game_Token_Yahan_Hoga",
        "Content-Type": "application/json"
    }
    payload = {"uid": uid, "action": "join_match"}
    
    # Loop chala kar baar-baar request bhejna
    for i in range(100):
        response = requests.post(url, json=payload, headers=headers)
        print(f"Request {i+1} Sent. Status: {response.status_code}")
        time.sleep(2) # Server ban se bachne ke liye delay
        
