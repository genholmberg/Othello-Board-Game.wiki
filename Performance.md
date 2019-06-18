There were two ways that we measured the performance of our AI, against human players and against other AI programs that were found online. The two human players just started playing Othello and have an understanding of how the program works. The total record of the AI within this testing is that 13 wins and 7 loses.

The other AI programs found online where their difficulty was set on levels between easy to intermediate, the AI won some of the games. The record of the AI playing against other AIs is 3 wins and 5 loses. This is not the best way of testing the skill of the AI, however the testing was consistent without bias. With the SEF searching with a depth of three moves down, the AI performs the best out of all the different depths.

The way that the AI could be a more challenging opponent is through optimizing the SEF. The SEF only checks for a few things such as, stability, disc parity, and the  current score. The SEF’s downfalls are it only uses those three factors.

The stability uses a static stability function, this places weights for each spot of the game board. The weights have to be edited by hand and are static throughout the whole game and stay the same between rounds. 

Disc parity measures how much in difference of discs are between the two players. This is not a good strategy in the Othello game. Since this acts similar to a greedy algorithm. A greedy algorithm would work if the game had more stable spots for the discs. However, since Othello does not have many stable spots where discs cannot be flipped. This method is not optimal (Sannidhanam and Annamalai, 2015). 

Scoring is not the best way of measuring the board configuration because majority of disc’s spots are not stable. This means that player can flip-flop from losing to winning and back to losing all within a few turns. This measurement is useful in taking back board control.