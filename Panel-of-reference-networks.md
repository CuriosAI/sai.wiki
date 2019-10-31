Comparing the strength of different networks is a tricky thing.

If you generate enough networks, you will easily find groups where there are _cyclical_ differences of strength, i.e. A>B>C>A, like in rock–paper–scissors.

So, to really rate a network "strength", the best way is to test it against a **fixed panel** of nets that are different enough in their style.

Our panel is composed of 16 networks. These are the latest in the alphabetical ordering of their hash (hence they start with `f...`). Moreover, if a very weak network happens to be in the panel, it gets permanently removed after two consecutive rounds with all lost games.

In this way, the panel evolves, but in a continuous way, with many networks being in common for long time 
(and longer as we progress). Moreover, it has always all levels of strength that allow to test the current networks.

If at some point one wants to compare any two networks, it is enough to make them play against the panel (e.g. completing the matches if -say- one of the two had a different earlier panel composition) and then look to the result.

The results of networks against the same panel can be studied as a multivariate statistical sample with many approaches (factor analysis, Pareto surfaces, etc.). We are not doing this anywhere soon, but the matches are there, just ready to be used.

Our [[progress pipeline|Progress#sai-pipeline]] add panel matches for one every 4 promoted networks. These matches have also the benefit to make the Bayes-Elo rating more robust and precise.