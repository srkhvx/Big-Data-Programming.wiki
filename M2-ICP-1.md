# Hi Welcome to ICP 1 of Module 2
This ICP is based on SPARK programming!

This ICP was Short and there is not much to explain but i will try my best to explain in detail!

So we had to do 2 tasks.
## Task 1: Multiple Transformations
I chose 3 Transformations.

### SortByKey(TRUE)
![](https://github.com/srkhvx/Big-Data-Programming/blob/Module2-ICP1/SortKey.JPG)

The Result of this will be shown later as you can see, this is used in combination with the other Transformation!

### ReduceByKey(sum)
![](https://github.com/srkhvx/Big-Data-Programming/blob/Module2-ICP1/ReduceKey.JPG)

Now we can visualize the results!
![](https://github.com/srkhvx/Big-Data-Programming/blob/Module2-ICP1/SortKeyResult.JPG)

You must be wondering about the H and I on the top, so in Alphabets, the Capitals take priority and thus first they sort all the capitals and then they sort the lower letters!

If the two capital letters are removed, we get following after the ReduceByKey(add)
![](https://github.com/srkhvx/Big-Data-Programming/blob/Module2-ICP1/SortedReduced.JPG)

Where as without the sortByKey() we have following!
![](https://github.com/srkhvx/Big-Data-Programming/blob/Module2-ICP1/ReduceKeyResult.JPG)

We also used a transformation called Distinct(), It gave us all the unique values!
![](https://github.com/srkhvx/Big-Data-Programming/blob/Module2-ICP1/Distinct.JPG)

Giving us:
![](https://github.com/srkhvx/Big-Data-Programming/blob/Module2-ICP1/DistinctResult.JPG)

Now lets move to Part 2
## Part 2: Actions

Here we used 3 Actions.

### Count()
This gives us the total number of words after Mapping
### Max()
This gives us the Maximum value, in terms of position when applied on key
### Min()
This gives us the Minimum value, in terms of position when applied on key



All three actions can be seen below!
![](https://github.com/srkhvx/Big-Data-Programming/blob/Module2-ICP1/Actions.JPG)

And their results are as follows:
![](https://github.com/srkhvx/Big-Data-Programming/blob/Module2-ICP1/MaxMinCount.JPG)