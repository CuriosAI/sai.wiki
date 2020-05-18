To help us you will need to: 
1. get [[credentials|Client registration]] for your computer(s);
2. [[install|How to install]] the program;
3. start the [[autoGTP client|Client-server communication]].
***
A brief explanation of what is happening on your machine after following 1, 2 and 3.

[SAI](http://sai.unich.it/), like [Leela Zero](http://zero.sjeng.org/), is a distributed effort to train a strong 19x19 Go engine. The learning procedure is based on alternating two steps.
1. Use the current network to play many games.
2. Use the latest games to train a better network.

Step 1 is the resource-critical step, so we want to do it in a distributed fashion, on as many computers as possible. Step 2 is done on our server and it is not the critical part.

To help the collective effort, you could put your PC up to play games for our server. If you have a powerful computer, you may probably spare part of its resources without feeling differences in your daily use. When you start the autoGTP client, your machine starts playing Go!

We have also a beautiful [leaderboard](http://sai.unich.it/leaderboard), where you can find a feedback about your contribution!

## Contributed games
The games that need to be played come in two kinds: 
* **self-plays**, which are used to train new networks;
* **matches**, which are used to evaluate new networks.

The self-plays are visible from the [SAI page](http://sai.unich.it/) by following the link [self-play games](http://sai.unich.it/self-plays).

The matches are visible from the [SAI page](http://sai.unich.it/) by following each one of the links "VS" in the "Test Matches" table.