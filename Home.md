
<p align="center">
  <img src="https://s13.postimg.org/n7szmnic7/Screen_Shot_2018-02-22_at_18.12.07.png">
</p>

# When to use Swift Finite State Machine

You can use for everything, as long as you know the user states and where you allow him to go next, accordingly to the actual state.
# My need and what made me create this class
When i was developing a game, me and my team got into a problem, we had to find a solution in order to know how we would control the player. An example: The player jumps, when jumping, we can't allow him to duck. To make this happen we needed a State Algorithm, something to help us know where the player is and where he can go. All the Finite State Machines in the internet were different from what we wanted to use, so instead of using one finite state machine from internet, i created another one to our game.

**Now, i am making this repository public, in order to help other people that has the need of using a state machine and didn't want to use all other finite state machines in the internet like me.**