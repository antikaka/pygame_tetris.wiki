The game - basically Tetris.

What works:

-Controls (space to rotate, left n right to move, down to speed up)

-Randomized pieces

-Piece preview of upcoming piece

-Cant go out of bounds, cant go into other pieces

-Button for game start and pause

-Pieces are colored (also randomized)

-Full line goes poof, points are calculated

-Once the stacking pieces reach the red line, game over


https://github.com/antikaka/pygame_tetris/assets/153006189/5acfde83-f4c7-4ed9-bde4-246444cc1ecf



Left to do:


-Difficulty increasing (after every poof, increase the default speed)

-Make the squares and I blocks less common (value system)

Visual representation of calculations for where you are allowed to stick (only on other pieces top) and that you are not allowed to go into inside of other pieces

The red hollow squares next to the current pieces sides are there to check if the move to left or to right is capable, thus either allowing it or not.

The red hollow squares on the pieces that are already in the playfield signify where the current piece can "stick" to.

https://github.com/antikaka/pygame_tetris/assets/153006189/51335dd4-d6b7-4e88-859e-6b6ed6352b23


Other pygame tests ive done:

First ive thought of doing an auto-battler (auto-chess) kind of game and ive used it as one of my projects for my coding learning course:

Drag and drop works, to create your own formation. When start is pressed, the pieces find the closest enemy and move towards it. Once they are near, they do to one closest enemy randomized damage (between 1-10) every tick. Once they lose their health points, they become dead, becoming dead bodies and get pushed out of the way by other fighters. 


https://github.com/antikaka/pygame_tetris/assets/153006189/e4ae51ad-1f21-44d0-924b-fcfe768e3d7f


After that I thought of doing a kind of TD (Tower Defense) game, so I was testing out first how a tower would work. (But after this, I got stuck with with trying to create a pathfinding that would work considering the player would be creating barriers after every round):



https://github.com/antikaka/pygame_tetris/assets/153006189/bd66f884-62f8-41ba-ad47-5dd05659098c

A drag n drop test:

https://github.com/antikaka/pygame_tetris/assets/153006189/8c103926-cba3-4f65-a8b9-b5ddafa0f98e


Collision test:


https://github.com/antikaka/pygame_tetris/assets/153006189/31a03935-379f-47e5-9db8-25d65df435b7







