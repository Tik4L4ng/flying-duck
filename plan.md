# Flying duck: build plan

Rules: one file called index.html. No libraries, downloads, image files or sound files. Runs by double-clicking.

## Step 1: First playable
- A wide farm scene with low trees. The view slides when aiming near the left or right edge.
- A crosshair follows the mouse. Space fires the slingshot rifle.
- One clay launches every 2 seconds, in different directions. It flies for 2 seconds, then drops.
- Clays are big green, medium blue and small red. A clay breaks when hit.

Acceptance checks:
- [ ] Move the mouse far right, then far left. The farm slides each way and stops at its edges.
- [ ] Crosshair on a clay + Space: the clay breaks. Firing at empty sky breaks nothing.
- [ ] A clay left alone starts to drop at about 2 seconds.

## Step 2: The full game
- Fire with a mouse click or Space. Unlimited bullets, no reloading.
- Points: green = 1, blue = 5, red = 10. The score shows at the upper right.
- Round 1 is 45 seconds, round 2 is 30 seconds. The score carries over. Round 2 launches a clay every 1.2 seconds.
- At the end: final score, type a nickname, then see the ranking.
- Play again resets score, timer and round. Exit shows "Thanks for playing" with the ranking and a Play again button.
- The ranking stays between games and clears when the browser closes.

Acceptance checks:
- [ ] Click and Space both fire. Each colour adds 1, 5 or 10 to the score at the upper right.
- [ ] Round 1 counts down from 45 and round 2 from 30, both stopping at 0. In 20 seconds: about 10 clays in round 1, about 16 in round 2.
- [ ] The typed nickname appears in the ranking. 3 games in a row each start at score 0 and 45 seconds, at the same speed, with earlier scores still listed. Exit works.

## Step 3: Ready to share
- "Flying duck" in the browser tab.
- A controls line: mouse to aim, click or Space to fire.
- A credits line with my name, "with help from AI".
- A "Best on a computer" message on phone-sized screens.

Acceptance checks:
- [ ] The tab says "Flying duck". The controls and credits are readable.
- [ ] Phone view shows the friendly message, not a broken game.
- [ ] One full game works, with everything from steps 1 and 2.

## Leave for later
Multiple users, a quacking duck.
- A smiling sun with rays.

## Extras after step 2 works
- Sounds when firing and when a clay is hit.
- Soft background music with an on/off button.


## Notes
- Score shows at the upper right of the screen.
- Target players: 4 years old.

## What runs in the end
- the code checks the timer for both round 1 and round 2
- once both timer ends, the variable score is retrieved and session storage for the ranking