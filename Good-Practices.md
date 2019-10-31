### Good Practices

When programming, it is a requirement to practice and exercise good practices to reduce stress on you and your peers. 

## Plan Ahead

Before writing code, plan out your algorithms, classes, variables, and more. Planning is important because it helps maintain a good code infrastructure and helps reduce the odds of producing incoherent spaghetti code which works inconsistently.

## Encapsulation is key

Follow the rules of encapsulation when making classes and writing code. Keep variables private, make use of constructors, and only access variables through getters and setters. Encapsulation also helps to make our code a little more abstract which is never a bad thing. When combined with good commenting and documentation, even a builder could code a bot.

## Constants and ports

Because of the nature of these values, it is sensible to keep constants and ports in their own classes to avoid making multiple variables which hold the same value. Keeping constants and ports in their own class also makes it easier for your peers to access and change those values in a moments notice, as all the data is localized.

## Use OI

Whenever you deal with external inputs or data, use the OI class only, never anything else. We do this to maintain a centralized structure and keep the code neat and clean. To get inputs, use getters to retrieve the information from the desired input and simply implement it into wherever needed.