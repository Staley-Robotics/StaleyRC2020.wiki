## Plan Ahead

Before writing code, plan out your algorithms, classes, variables, and more. Planning is important because it helps maintain a good code infrastructure and helps reduce the odds of producing incoherent spaghetti code that works inconsistently.
# ----What are some steps to plan? Should we write it down?
## Encapsulation is key

Follow the rules of encapsulation when making classes and writing code. Keep **instance** variables private, make use of constructors, and only access variables through getters and setters. Encapsulation also helps to make our code a little more abstract which is never a bad thing. When combined with good commenting and documentation, even a builder could code a bot.
# ----What is encapsulation bro. what do you mean private. what are constructors. what are getters and setters. nobody knows what this is when they first start. also that last sentence is 100% gay. "even a builder could read our code"

## Constants and ports

Because of the nature of these values, it is sensible to keep constants and ports in their own classes to avoid making multiple variables which hold the same value. Keeping constants and ports in their own class also makes it easier for your peers to access and change those values in a moments notice, as all the data is _localized_ **together**.
# ----change the intro, its bad. what are the constants and ports from/for?

## Use OI

Whenever you deal with external inputs or data, use the OI class only, never anything else. We do this to maintain a centralized structure and keep the code neat and clean. To get inputs, use getters to retrieve the information from the desired input and simply implement it into wherever needed.
# ----What is OI? what is any of this mean? Where do they come from and where do they go?