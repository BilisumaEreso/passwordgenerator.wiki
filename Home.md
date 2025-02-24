Welcome to the passwordgenerator wiki!
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Document</title>
    <style>
    body {
  background-color: rgb(24, 24, 39);
  color: white;
  padding: 50px 30px;
  font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto,
    Oxygen, Ubuntu, Cantarell, "Open Sans", "Helvetica Neue", sans-serif;
}
h1 {
  font-size: 3rem;
}
p {
  color: rgb(190, 183, 183);
  font-size: 1.5rem;
}
button {
  background-color: rgb(41, 160, 41);
  color: rgb(199, 217, 217);
  border: 0;
  margin-top: 50px;
  width: 200px;
  height: 40px;
  font-size: 1.2rem;
  border-radius: 8px;
}
#text {
  color: rgb(142, 214, 70);
  font-style: italic;
}
#show {
  display: flex;
}

#pass-one,
#pass-two {
  width: 240px;
  border: 0;

  margin-right: 25px;
  height: 35px;
  background-color: rgb(38, 35, 35);
  border-radius: 5px;
  color: rgb(141, 224, 17);
  padding: 4px 20px;
  font-size: 1.1rem;
}
#line {
  width: cover;
  border: 1px gray solid;
  margin: 50px 0;
}
   </style>
  </head>
  <body>
    <h1>
      Generate a
      <div id="text">random password</div>
    </h1>
    <p>Never use an insecure password again.</p>
    <button id="genrate" onclick="generate()">Generate passwords</button>
    <div id="line"></div>
    <div id="show"><p id="pass-one"></p>
        <p id="pass-two"></p></div>
    
    <script>
    const characters = ["A","B","C","D","E","F","G","H","I",
    "J","K","L","M","N","O","P","Q","R","S","T","U","V",
    "W","X","Y","Z","a","b","c","d","e","f","g","h","i",
    "j","k","l","m","n","o","p","q","r","s","t","u","v",
    "w","x","y","z", "0", "1", "2", "3", "4", "5", "6",
     "7", "8", "9","~","`","!","@","#","$","%","^","&",
     "*","(",")","_","-","+","=","{","[","}","]",",","|",
     ":",";","<",">",".","?","/"];
let passOne=document.getElementById("pass-one")
let passTwo=document.getElementById("pass-two")
function generate(){
    let password=":"
    let pass=":"
   for (let i=0;i<8;i++){
    let char=Math.floor(Math.random()*91)
    password+=characters[char]
   }
    passOne.textContent=password
   for (let i=0;i<8;i++){
    let char=Math.floor(Math.random()*91)
    pass+=characters[char]
   }
   passTwo.textContent=pass
}
    </script>
  </body>
</html>