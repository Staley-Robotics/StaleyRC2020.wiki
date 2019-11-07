Commenting code is a very important component of programming and collaboration, as it allows other developers to easily gain an understanding of your code and work quicker, rather than using time to read and understand how the code works. Ideally, when documenting your code, it should be descriptive enough for anyone to understand what the code actually does. Comment until your grandma could understand what the code does!

# ---- Ethan what do you use to comment. Where are the keys on your keyboard? Very explicitly state what you comment with an example from robot code.
## Labels and Headings
When creating related variables, or writing pieces of code which are used for similar pieces of the bot, it is important to label these blocks of code to help others identify these particular sections. For example, when you make the variables to hold speed controller ports, it is important to put them all under a label which states that those particular variables hold the speed controller ports. 

To do this, use the notation shown below
```java
// *** This is the label ***
```
# -----Ethan add example of the label. also the wording is too wordy. Also that label creates a multiline comment without closing it. /* this is a multiline comment */

## Explanations
It is imperative that when making methods, classes, algorithms and more, that you explain them. When writing the explanation, make sure you are clear and concise; ensure that any individual can understand what the block of code 
does!

To do this, use the notation shown below
```java
/** This is an explanation **
```

You can also do
```java
/**
* This
* is
* an
* explanation
**/
```

# Ethan dustin says take everything below this out and talk about javadoc.
When explaining methods, it is also important to add the ```@param ``` and ```@return ``` syntax to your comment.
```@param ``` explains the parameters of the method and what the user needs to input for the method to work.
```@return ``` explains what the method returns.

This is done by
```java
/** This is a comment
* @param the parameter needs a string assigned to a value Dustin
* @return string which contains isBad
**/

Comment good and you will find success!

