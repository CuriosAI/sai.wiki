_draft_



SAI learning pipeline is different from the one chosen for Leela Zero.

The latter was based on AlphaGo Zero paper, while the former is more similar to what is described in AlphaZero paper.

We perform a fast-paced cycle.

1. gen=0, current_net=random, n=1
2. current_net plays 2560 whole self-play games, with variable komi, distributed according to current_net evaluation of the starting position where the goban is empty
3. current_net starts playing branches of self-play games
4. when the game count reaches 3072 games, training starts, based on all the available self-plays of the last n generations
5. during training, a variable number of networks are generated (currently, 10 networks at 2000 training steps one from the other)
6. test matches are added between the new networks and current_net. These matches can be identified because they are 50 games long
7. let chosen_net be the network which performs best against current_net
8. current_net continues playing branches of self-play games
9. when the game count reaches 3840 games, test matches are added between recent networks (the one promoted at generations gen-1, gen-2, gen-5, gen-8, gen-11) and chosen_net, to get a more precise evaluation of chosen_net Elo. These matches can be identified because they are 40 games long
10. if gen % 4 == 0, test matches are added between the networks in the panel and chosen_net, to get a more precise evaluation of chosen_net Elo. These matches can be identified because they are 30 games long
11. gen++, current_net=chosen_net, if reasonable: n++, goto 2.
