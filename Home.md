Guardian is a new AntiCheat plugin for Sponge and is designed to be as extensible and configurable as possible. This can make it tricky to navigate for administrators and other developers. So this documentation will aim to resolve that.

# What is it?

An AntiCheat is a way to defend against annoying hackers on your server. AntiCheats can work in many different ways, such as protecting the client from injection and modification, to what Guardian does which is server-side checking of players actions. Guardian uses math to check movement displacement, head snaps and many more to encounter what would not be possible in just Vanilla. It then can then calculate a severity, which then passes through heuristics to improve its accuracy, till it finally reaches the various penalties on the player.