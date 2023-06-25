Welcome to Bang! This is an Entity Component System (or just ECS) as a library to support whatever engine you're currently working on. Notice that, as of today, breaks a lot of rules in ECS as well. This is because, as I was making my engine and game with it, I realized that there are a lot of rules and flexibility that you can get with ECS and the "classic" style of making games.

Basically, when you want to get performance: use ECS as much as you can. This may get bureaucratic and tricky. 
When you want to be **creative**: use state machines and custom draw components! This is where we break the "ECS" pattern, but it clearly works very well when iterating fast.

What I ended up doing, most of the time, is starting with a state machine and then moving on to a system in ECS. As I get more used to it, I started to realize that ECS is actually even easier to reason with.

As of today, this library let's you break a lot of rules that "classic" ECS would just yell at you. The whole point of this library is letting you experiment things in a lot of different ways, whatever you're most comfortable with. Do you like doing everything event based? We got you. Do you like doing everything super performative and clean? We got you. You just want state machines and forget that ECS was there? It's fine by me.