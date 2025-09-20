<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Responsive Units</title>
    <style>
        body{
            background-color:whitesmoke;
        }
        .percent{width: 30%; background-color: aqua;padding: 10px;}
        .em{font-size: 15px;}
        .em span {font-size: 2em; color: red;}
        .rem {font-size: 1.5rem; color: blueviolet;}
        .vw{font-size: 8vw; color: orange ;}
        .vh{font-size: 30vh;color: chartreuse;}
        .vmin{font-size: 5vmin; background-color: pink;}
        .ch{width: 25ch;}
    </style>
</head>
<body>
    <div class="percent">80% width (percentage)</div>
    <p class="em">This is a default 16px font.
    <span>2em (relative to parent)</span></p>
    <p class="rem">1.5rem (relative to root)</p>
    <h2 class="vw">8vw</h2>
    <h2 class="vh">30vh (viewport height)</h2>
    <p class="vmin">Sample text with 5vmin (small scale)</p>
    <input class="ch" type="text" value="Input box 25ch wide">
</body>
</html>
