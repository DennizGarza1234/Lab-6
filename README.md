### Exploratory Testing vs. White-Box Testing

Exploratory testing allowed me to interact with the counter application and test its buttons without relying on the source code. I discovered that the counter could go below zero, that the Increment and Decrement buttons worked, and that Reset returned the counter to zero.

White-box testing involved examining the source code and creating tests for specific statements and functions. I used Jest and React Testing Library to test the initial count, Increment, Decrement, Reset, and a sequence of multiple actions.

One advantage of exploratory testing is that it allows testers to discover unexpected behavior through hands-on interaction. One advantage of white-box testing is that it helps verify that specific parts of the code execute.

Both approaches were useful because exploratory testing focused on the application's behavior, while white-box testing focused on the code. Using both provided a more complete way to test the counter application.