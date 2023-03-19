### To code this game I tried to make sure: 

* Never to copy-paste.
* Change the name of variables to to better match their roll in the application.
* Make sure I understood any piece of code I put in, to the degree that I understood what it did within my code.
* To improve it by trying not to repeat pieces of code.
* To add things of my own to make it more personal and interesting, not just for me coding it, but for whoever might be playing the game.

### How I Went About It

* First I watched the full video several times.
* I wrote the HTML and CSS which I was comfortable doing and changed the look of the game.
* With pen and paper and wrote a list of the functions that were coded in the video.
* started coding.

Following I will try to explain the very basics of the game.

The game is pretty simple. There are four buttons that when activated make a sound and flash. The computer plays a sequence that you have to repeat and you win the game when you reach the end of the sequence which in our case is 20. The computer will start with 1 flash, then your turn to imitate, and in this way it will increment 1 more flash each time.

We will need to find a way to tell the computer to activate the buttons, by doing it once the first time, then twice and so on. 
The simplest way would be to manually create an array of 20 numbers from 1 to 4 (since there are four buttons) but we also want the computer to play a different sequence each time we play a new game. 

We start with an empty array called `computerSequence`. We use an empty array because we want to create an entirely new sequence each time we play.

`Math.floor(Math.random() * 4) + 1` will give us a number between 1-4. 

We need to repeat that process 20 times and add the numbers to our empty array:

```javascript
for (let i = 0; i < 20; i ++) {
    computerSequence.push(Math.floor(Math.random() * 4) + 1);
}
```

So now we create a function so that when we press the start button it will, among other things we'll see later, create a new sequence:

```javascript
const playGame = () => {
    for (let i = 0; i < 20; i ++) {
        computerSequence.push(Math.floor(Math.random() * 4) + 1);
    }
};
```
And of course we would have an event listener on the start button that would look a bit like this:

```javascript
startButton.addEventListener('click', () => {
    playGame();
})
```

So now we have our sequence of 20 numbers. What next? 

we tell the computer that every time a number between 1 and 4 comes up, a corresponding button will flash and play sound. All we do is name our buttons from 1-4 and create some functions that will do just that, play a sound and flash the colour. But how?


Let's start with a variable called `numberOfFlashes` that will simply count the number of times the computer has activated a button. We will set it to start at 0.

```javascript
let numberOfFlashes = 0;
```

we also need a variable that will keep record of which round we are in:

```javascript
let round = 1;
```

One more thing, when the game starts obviously it is the computer's turn to flash the button, so going back to our function `playGame`:

```javascript
const playGame = () => {
    for (let i = 0; i < 20; i ++) {
        computerSequence.push(Math.floor(Math.random() * 4) + 1);
    }
    computerTurn = true;
};
```

Above we have our good old `playGame` function and we added `computerTurn = true`, which means just that: it is the computer's turn.

So when it's the computer's turn, again i will flash and play a sound:

```javascript
    if (computerTurn) { 
            if (computerSequence[numberOfFlashes] === 1) {
                playAudio();
                flashColour();
            }
            if (computerSequence[numberOfFlashes] === 2) {
                playAudio();
                flashColour();
            }
            if (computerSequence[numberOfFlashes] === 3) {
                playAudio();
                flashColour();
            }
            if (computerSequence[numberOfFlashes] === 4) {
                playAudio();
                flashColour();
            }
    }
```
Ok, bear with me. Remember `numberOfFlashes = 0`? 

So the code above is saying that if the first index of our computer sequence is 1, then activate button 1; if 2 then button 2, and so on.

so the code above will evaluate the if statement and play the first index (index 0) of our `computerSequence`.

In oder to play index 1 we just need to increment `numberOfFlashes` so we add `numberOfFlashes ++` to our code. 

```javascript
 if (computerTurn) { 
            if (computerSequence[numberOfFlashes] === 1) {
                playAudio();
                flashColour();
            }
            if (computerSequence[numberOfFlashes] === 2) {
                playAudio();
                flashColour();
            }
            if (computerSequence[numberOfFlashes] === 3) {
                playAudio();
                flashColour();
            }
            if (computerSequence[numberOfFlashes] === 4) {
                playAudio();
                flashColour();
            }
           numberOfFlashes ++;
    }
```

Two things here first. We need to make sure the buttons are activated one by one, so we add a timer, as follows:

```javascript
if (computerTurn) { 
        setTimeout(() => {
            if (computerSequence[numberOfFlashes] === 1) {
                playAudio();
                flashColour();
            }
            if (computerSequence[numberOfFlashes] === 2) {
                playAudio();
                flashColour();
            }
            if (computerSequence[numberOfFlashes] === 3) {
                playAudio();
                flashColour();
            }
            if (computerSequence[numberOfFlashes] === 4) {
                playAudio();
                flashColour();
            }
            numberOfFlashes ++;
        }, 200);
    }
```

Second, we need a function that repeats this code, so that as `numberOfFlashes` increments the code above runs again.

For that, we first put the code inside a function, which we're gonna call `gameTurn` and I will explain why it's called that in a minute:

```javascript
const gameTurn = () => {

    if (computerTurn) { 
        setTimeout(() => {
            if (computerSequence[numberOfFlashes] === 1) {
                playAudio();
                flashColour();
            }
            if (computerSequence[numberOfFlashes] === 2) {
                playAudio();
                flashColour();
            }
            if (computerSequence[numberOfFlashes] === 3) {
                playAudio();
                flashColour();
            }
            if (computerSequence[numberOfFlashes] === 4) {
                playAudio();
                flashColour();
            }
            numberOfFlashes ++;
        }, 200);
    }
};
```


**Side Note:**
I'm not explaining here the functions `playAudio()` and `flashColour()`, but just note that each of those activate all four buttons.

Enter `setInterval`, a built-in function that will repeat our code on an on, so that as we increment `NumberOfFlashes` all indexes of `computerSequence` will run.
`setInterval` takes at least 2 parameters, the function you'll be running and the time gap between running it again. Our function then will look like this:

```javascript
setInterval(gameTurn, 600);
``` 

Now, `setInterval` generates an Id that we will use whenever we need to stop the function running again, and we capture it like this:

```javascript
intervalId = setInterval(gameTurn, 600);
```

with the pice of code above, we  start running the `gameTurn` function and at the same time store the id in the variable `intervalId`. 
Whenever we want to stop the function from running we simply type:

```javascript
clearInterval(intervalId)
```

## Ok, Let's Recap

so far we have created an array of 20 random numbers from 1-4:

```javascript
for (let i = 0; i < 20; i ++) {
    computerSequence.push(Math.floor(Math.random() * 4) + 1);
}
```
which we then add to our `playGame` function: 

```javascript
const playGame = () => {
    for (let i = 0; i < 20; i ++) {
        computerSequence.push(Math.floor(Math.random() * 4) + 1);
    }
    computerTurn = true;
};
```
Now, inside the function `PlayGame()` we add the `setInterval` so that the `gameTurn` function can run:

```javascript
const playGame = () => {
    for (let i = 0; i < 20; i ++) {
        computerSequence.push(Math.floor(Math.random() * 4) + 1);
    }
    computerTurn = true; 
    intervalId = (setInterval(gameTurn, 600));
};
```

---

Now we need to tell the computer: play one button only, let me copy the move, then activate the same button plus another button, let me copy that move, etc. 

We do that by comparing `numberOfFlashes` with `round` variables, like so:

```javascript
if (numberOfFlashes === round) {
        computerTurn = false; 
    }
```

For example, when the game starts: 
* `numberOfFlashes = 0` and `round = 1`, therefore `computerTurn = true`.
* The computer will read index 0 from `computerSequence`, flash a button and change `numberOfFlashes` to 1.
* At that point `numberOfFlashes = 1` and `round = 1` so `computerTurn = false`.

Now that `computerTurn = false` we need to stop our `gameTurn` function from running:

```javascript
const gameTurn = () => {
    if (numberOfFlashes === round) {
        computerTurn = false; 
        clearInterval(intervalId);
    }
    ....
```

Above is our `gameTurn` function and we added `clearInterval(intervalId)` which stops the function from running again.

>
>
## Our Turn to Play

So now it is our turn to play. We need to do a couple of things:
* First of course, to check whether we have made a mistake or not.
* if we make a mistake, then it's game over.
* if we don't, we're good and it's the computer's turn again.

We create a function called `checkPlayerRound` that will do a few things including the following:

```javascript
const checkPlayerRound = () => {
        round ++;
       }
```
it will increment `round` to  `round = 2` after we've finished playing, so that now `numberOfFlashes` is still 1 but `round` is 2, therefore:

```javascript
numberOfFlashes !== round
```
```javascript
computerTurn = true
```

Remember this?

```javascript
if (numberOfFlashes === round) {
        computerTurn = false; 
    }
```

But we want to give the computer a turn only if we didn't make a mistake.

Let's start by storing the sequences we will be playing. We begin with an empty array:

```javascript
let playerOrder = [];
```
and each time we press a button we add the button's id (1, 2, 3, or 4) to the array. In pseudo code: 

```javascript
allButtons.forEach(button => {
    button.addEventListener('click', () => {
       
            if 'button 1':
                playerOrder.push(1);
                
            if 'button 2':
                playerOrder.push(2);

            if 'button 3':
                playerOrder.push(3);
                
            if 'button 4':
                playerOrder.push(4);  
            });
}   
```

Ok, now that we are storing the buttons we're pressing in a variable called `playerOrder` we use it to compare it to the computerSequence:

```javascript
if (playerSequence[playerSequence.length -1] !== computerSequence[playerSequence.length - 1]) {
        noErrors = false;
    }
```

Let me explain this. Say we are on round 10, so `playerSequence` has 10 items in it. 


if the 10th item in playerSequence is not the same as the 10th item in the computerSequence then we have an error.


If we made a mistake then it's game over:

```javascript
if (noErrors === false) {
        gameOver();
    }
```

And we add that code to our `checkPlayerRound` function:

```javascript
const checkPlayerRound = () => {
    if (playerSequence[playerSequence.length -1] !== computerSequence[playerSequence.length - 1]) {
        noErrors = false;
    }

    if (noErrors === false) {
        gameOver();
    }
        round ++;
}
``` 

Almost. We need to wrap the `round ++` in an 'if' statement.  If we haven't made an error, we tell the computer that when the `playerSequence`'s length  matches the `round` then increment `round` and that will trigger the `computerTurn`.

```javascript
if (round === playerSequence.length) {
        round ++;
    } 
```
For example:
* The game starts, `computerTurn = true`
* The computer flashes once, `numberOfFlashes` increments by one.
* `ComputerTurn = false`
* We play, and `checkPlayerRound` runs, if no mistakes then:
* `round` increments and 
* `computerTurn = true`
* Computer plays.
and so on and so forth.

So in our previous pseudo-code we need to add the `checkPlayerRound` function:

```javascript
allButtons.forEach(button => {
    button.addEventListener('click', (event) => {
       
            if 'button 1':
                playerOrder.push(1);
                checkPlayerRound();
                
            if 'button 2':
                playerOrder.push(2);
                checkPlayerRound();
            if 'button 3':
                playerOrder.push(3);
                checkPlayerRound();   
            if 'button 4':
                playerOrder.push(4);  
                checkPlayerRound();
            });
} 
```

so that every time we press a button it checks if it's correct or not and switches turns when needed.

Of course the game cannot  continue for ever, so we add this piece of code to `checkPlayerRound`:

```javascript
if (playerSequence.length === 20) {
        winGame();
    }
```

This says: if you have reached 20 rounds with no mistakes then you win. The `win()` function then will end the game and play a sound.

So all together, the `checkPlayerRound` will look more or less like this:

```javascript
const checkPlayerRound = () => {
    if (playerSequence[playerSequence.length -1] !== computerSequence[playerSequence.length - 1]) {
        noErrors = false;
    }

    if (noErrors === false) {
        gameOver();
    }

    if (playerSequence.length === 20) {
        winGame();
    }

    if (round === playerSequence.length) { ///this piece of code generates the next round
        round ++;
    } 
}
```

## Finally...

The last few things I would like to explain are:

In our `checkPlayerRound`, once we play our round and there are no error, we need to make a few changes:

* `playerSequence = 0`, so that so empty the sequence that we're about to fill in again in our next round.

* `computerTurn = true`, so that gameTurn runs again.

* `numberOfFlashes = 0`. If this is not there, the code won't brake, but it will create an issue, the computer won't play the whole sequence again, but only the next index in `computerSequence`, so e.g. if the sequence was 1, 2, 3, 4, the program would play 1, and we play 1, then it will play 2, and we'd still have to play 1, 2, then it will play 3, and we'd have to play 1, 2, 3. You get the idea.

* `intervalId = setInterval(gameTurn, 600)`, this is very important, as it will start running `gameTurn` again.

so the `checkPlayerRound` will now look more like this:

```javascript
const checkPlayerRound = () => {
    if (playerSequence[playerSequence.length -1] !== computerSequence[playerSequence.length - 1]) {
        noErrors = false;
    }

    if (noErrors === false) {
        gameOver();
    }

    if (playerSequence.length === 20) {
        winGame();
    }

    if (round === playerSequence.length) { 
        round ++;
        playerSequence = [];
        computerTurn = true;
        numberOfFlashes = 0;
        setTimeout(() => { 
        intervalId = setInterval(gameTurn, 600);
        }, 500) 
    } 
}

and the last thing to explain is `resetGame`. We reset the game every time we press the start button, and every time there is game over.

```javascript
const resetGame = () => {
    computerSequence = [];
    playerSequence = [];
    numberOfFlashes = 0;
    intervalId = 0;
    round = 1; 
    win = false;
    noErrors = true;;
}
```
This resets all the variables, including the `intervalId`. 

`resetGame()` would then be included in `playGame()` and `gameOver()`.

Within `checkPlayerRound`:

```javascript
 if (noErrors === false) {
        gameOver();
        resetGame();
    }
```

and :

```javascript
const playGame = () => {
    resetGame();
    for (let i = 0; i < 20; i ++) {
        computerSequence.push(Math.floor(Math.random() * 4) + 1);
    }
    computerTurn = true;
    intervalId = (setInterval(gameTurn, 600));
};
```

I hope it all makes sense. If it doesn't and you've only read this, then try coding it yourself, it might then work!!