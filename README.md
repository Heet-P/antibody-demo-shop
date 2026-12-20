# antibody-demo-shop

The live target for [Antibody](https://github.com/dhrumil246/AntiBody), a self-healing deploy
loop.

Every **Break My App** in the Antibody dashboard commits a feature deploy that carries a real
bug to `main` here, the way a late-night deploy would land. Antibody catches the bug from live
traffic, has a swarm of agents write a patch, proves it through five gates (including tests the
agents never saw), and hot-swaps it in front of traffic. Then it opens a pull request on this
repo with the verified patch and a postmortem, so a human can review and merge it in the
morning.

If no patch passes, Antibody reverts `main` and opens an issue with the postmortem instead.
