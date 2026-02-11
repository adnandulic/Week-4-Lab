# Lab 04 - SOP/POS and KMaps

Group 56: Shadrick Zulu & Adnan Dulic

In this lab, you’ve learned how to apply KMaps, Sum Of Products and Products of
sums to simplify digital logic equations. Then, you’ve proven out that they work
using an implemented design on your Basys3 boards.

## Rubric

| Item | Description | Value |
| ---- | ----------- | ----- |
| Summary Answers | Your writings about what you learned in this lab. | 25% |
| Question 1 | Your answers to the question | 25% |
| Question 2 | Your answers to the question | 25% |
| Question 3 | Your answers to the question | 25% |

## Lab Summary

Summarize your learnings from the lab here.

This lab, we continued to work with logic and seeing how a truth table can be simplified to get the same exact results. Our naive test has 8 assignments whereas our min and max terms both have 3 assignments and reach the exact same result. 

## Lab Questions

### Why are the groups of 1’s (or 0’s) that we select in the KMap able to go across edges?

The groups of 1's and 0's that we select on the KMap are allowed to go across edges because all the groups we make on the KMap have to be in groups of 2^n numbers where n can be divided by 2. Groups can be 2, 4, 8, etc.

### Why are the names Sum of Products and Products of Sums?

The names Sum of Products comes from all the variables in the equation being multiplied together and then added together.
Product of Sums is the opposite with all variables being added and the results then multiplied together. 

### Open the test.v file – how are we able to check that the signals match using XOR?

The test.v file uses XOR to check if signals match because the Untitled graph that is produced with the LEDs shows LED[0] always off and LEDs[1] and [2] on, with both outputs being different means the output is turned on. The code checks specifically that they do not equal zero and since the output is 1,the code can continue to run.

