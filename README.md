# Code-1cudfut
Javascript code compilation

function booWho(bool) {
  return typeof bool === "boolean";
}

// Example calls
console.log(booWho(true)); // returns true
console.log(booWho(false)); // returns true
console.log(booWho([1, 2, 3])); // returns false
console.log(booWho("true")); // returns false


function maskEmail(email) {
  const [localPart, domain] = email.split("@");
  const firstChar = localPart[0];
  const lastChar = localPart[localPart.length - 1];
  const mask = "*".repeat(localPart.length - 2);
  return firstChar + mask + lastChar + "@" + domain;
}

<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Drum Machine</title>
    <link rel="stylesheet" href="styles.css">
  </head>
  <body>

    <div id="drum-machine">
      
      <p id="display">Press a Key</p>

      <div id="pad-bank">
        <button class="drum-pad" id="Heater-1">
          Q
          <audio class="clip" id="Q" src="https://s3.amazonaws.com/freecodecamp/drums/Heater-1.mp3"></audio>
        </button>
        <button class="drum-pad" id="Heater-2">
          W
          <audio class="clip" id="W" src="https://s3.amazonaws.com/freecodecamp/drums/Heater-2.mp3"></audio>
        </button>
        <button class="drum-pad" id="Heater-3">
          E
          <audio class="clip" id="E" src="https://s3.amazonaws.com/freecodecamp/drums/Heater-3.mp3"></audio>
        </button>
        <button class="drum-pad" id="Heater-4">
          A
          <audio class="clip" id="A" src="https://s3.amazonaws.com/freecodecamp/drums/Heater-4_1.mp3"></audio>
        </button>
        <button class="drum-pad" id="Clap">
          S
          <audio class="clip" id="S" src="https://s3.amazonaws.com/freecodecamp/drums/Heater-6.mp3"></audio>
        </button>
        <button class="drum-pad" id="Open-HH">
          D
          <audio class="clip" id="D" src="https://s3.amazonaws.com/freecodecamp/drums/Dsc_Oh.mp3"></audio>
        </button>
        <button class="drum-pad" id="Kick-n-Hat">
          Z
          <audio class="clip" id="Z" src="https://s3.amazonaws.com/freecodecamp/drums/Kick_n_Hat.mp3"></audio>
        </button>
        <button class="drum-pad" id="Kick">
          X
          <audio class="clip" id="X" src="https://s3.amazonaws.com/freecodecamp/drums/RP4_KICK_1.mp3"></audio>
        </button>
        <button class="drum-pad" id="Closed-HH">
          C
          <audio class="clip" id="C" src="https://s3.amazonaws.com/freecodecamp/drums/Cev_H2.mp3"></audio>
        </button>
      </div>
    </div>

    <script src="script.js"></script>
  </body>
</html>
const email = "apple.pie@example.com";
console.log(maskEmail(email));





