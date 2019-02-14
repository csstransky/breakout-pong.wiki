Welcome to the breakout-pong wiki!
Here's our base design:

just got done talking to Tuck, and I think it's better to go with your original idea of breakout. Here's the game:
image.png
It'll be a combo of breakout and pong, where:
+1 break block
+10 score on opponent (board will then reset)
-5 score on yourself (game keeps going, but a ball respawns on your paddle to be launched)

As for how we're going to make this, I think we should build this in 4 stages:
Stage 1:
+ Get join screen working
+ Get lobby working
+ Get two paddles moving on screen controlled by respective player (mouse or arrow keys fine)
+ All genserver and supervisor stuff should be working here

Stage 2:
+ Add two balls with simple physics (ball will move the same way no matter where it hits the paddle)
+ Balls appear from arbitrary location with no player launching
+ Add blocks that can appear and dissappear
+ Add scoring here
+ Game resets every score (including scoring on self)

Stage 3:
+ Add advanced ball physics (where the ball hits the paddle will change its physics, middle of paddle goes straight-ish, end of paddle causes obtuse angle)
+ Allow for ball launching, ball will start at player's paddle
+ Ball speed increases every for block broken, kinda like Space Invaders
+ Add block strength? (blocks take multiple hits, change color)
+ Game resets only on opponent scores, scoring on yourself will minus 5 points, but ball will respawn on your paddle to be launched

Stage 4 (extra):
+ 2-4 player multiplayer
+ Power ups (multiple balls, larger paddle, smaller paddle for opponent)
+ Power ups that scroll down screen to be collected by paddle instead of instantly breaking the block and getting it
+ Fancy graphics
+ Other crazy ideas

As for server updates, here's what Tuck told me:
Option A:
+ Send updates to both players every tick with no thought

Pros: Easy to implement
Cons: Will look jittery, and will be limited heavily by latency and React's 30 fps cap

Option B:
+ Send update for ball only when it hits something (ball will have to be a set of animations, or a function of where it will travel)
+ (Advanced) Update ball only when it hits a paddle (only change ball function when it hits the paddle, causing for the ball function to change to something else based on where it hit the paddle)
+ Send update for every broken block
+ Send update for all enemy player movements

Pros: Will look much smoother as the web browser will now take a majority of processing power for everything but the opponent's paddle (their paddle might look jittery, but it won't affect the player's actual experience)
Cons: Much harder to implement