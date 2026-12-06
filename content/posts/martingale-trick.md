---
title: "Martingales"
date: 2026-11-01
draft: false
description: 
tags: ["research"]
---

## Little trick with martingales
Imagine someone ask you the following question: if you flip a coin everyday, how many days would it take until you get heads 10 days in a row? A month? A year? 

One thing you could try is to calculate the days it take for each possibility, but that would take forever, as there are infinitely many scenarios! What we can do, however, is to transform it into a casino scenario.

Now imagine you are running a casino with a single game. Every day, a new player walks in with a dollar, and all the players bet all their money on heads. You then flip a coin. If its heads, you pay out what the players betted. If its tails, all the players have their bets wiped out. We can see that this is a zero-sum game: each day the player bets all their money, and there are equallly likely chances that you have to pay out what they bet, or you gain what they bet, which averages to a net gain of 0. The amount of money you have each day as the casino is then a martingale, as the average amount of money you have the next day is the same as today.

This is the exact example that motivates a martingale: based on the information today, you can predict the average outcome of the next day. What is powerful about martingales, however, is how their behaviour given a stopping time could be predicted.

Let's stop at the moment we get 10 heads in a row. At this point, the player who arrived 10 days ago would net a fortune of 1024 dollars, followed by the player who arrived 9 days ago with 512 dollars, and all the way until the first player. The total amount you owe would be 2046 dollars, but you also gain one dollar for each day when a new player comes in with the dollar. Thus, the average amount at this point would be the average number of days it take to reach this point, minus 2046.

Here is where the power of martingale kicks in: the optional stopping time theorem for martingales let us know that the average outcome of our zero-sum game at our stopping time will just be 0. Thus, the average number of days it take will just be 2046.

## More on martingales processes
The above is an application of martingales, which can be used in almost any stopping-time problems. In reality, we don't just work with these discrete-time martingales, which evolve at separated times. Continuous-time martingales, which evolve at every instant, are the backbones behind stochastic calculus, as they are used to build stochastic integrals. Oxford also offers a course on it, and I am planning to write a refined summary of the notes in the future.

