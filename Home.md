Welcome to the data structure algorithm wiki!

Reference Link :

 It provided good overview on top improvement  DS and algorithm 
 https://github.com/TSiege/Tech-Interview-Cheat-Sheet.  

It provided all the algorithm and interview Questions  : https://github.com/pedrovgs/Algorithms 

Its complete reference for DSA (all program language code,desc, video link,etc)   https://github.com/thepranaygupta/Data-Structures-and-Algorithms 




List of Data Structures 
1. ArrayList/List 
2. Queue
3. Stack
4. LinkedList 
5. Hashmap
6. Set
7. Graph


# List of Algorithms :

## 1. Sorting Algorithms 
  [Quick animation  on sorting algorithms .  Very good idea on each sorting algorithms ](https://www.toptal.com/developers/sorting-algorithms)

  [Java program for each algorithms ](https://algs4.cs.princeton.edu/cheatsheet/)

* Selection sort 
* Insertion sort
* Merge Sort
* Quick sort
* Bubble sort


### Selection Sort 

Description : https://github.com/TSiege/Tech-Interview-Cheat-Sheet#selection-sort  

Sample program 1 : https://gist.github.com/codelance/4186240 

Sample program 2 : https://github.com/pedrovgs/Algorithms/blob/master/src/main/java/com/github/pedrovgs/problem75/SelectionSort.java 

**What you need to know?**

> Inefficient for large data sets.

> Very simple to implement.

**Time Complexity**

> Best Case Sort: O(n^2)


> Average Case Sort: O(n^2)


> Worst Case Sort: O(n^2)


Space Complexity

> Worst Case: O(1)

###  Insertion sort 

Definition

A comparison based sorting algorithm.

Iterates left to right comparing the current cursor to the previous item.
If the cursor is smaller than the item on the left it swaps positions and the cursor compares itself again to the left hand side until it is put in its sorted position.
As the algorithm processes the data set, the left side becomes increasingly sorted until it is fully sorted.
Changes the array in place.


What you need to know
1. Inefficient for large data sets, but can be faster for than other algorithms for small ones.
2. Although it has an O(n^2) time complexity, in practice it is slightly less since its comparison scheme only requires checking place if it is smaller than its neighbor.

> Time Complexity
> Best Case: O(n)
> Average Case: O(n^2)
> Worst Case: O(n^2)


Space Complexity

Worst Case: O(n)

Visualization

![insertion sort demo](https://camo.githubusercontent.com/ac772dfad98df54c1658e98dcfeb11f76aa7e7f027558554067c9eeef219d852/68747470733a2f2f75706c6f61642e77696b696d656469612e6f72672f77696b6970656469612f636f6d6d6f6e732f302f30662f496e73657274696f6e2d736f72742d6578616d706c652d33303070782e676966)

(source: Wikipedia, Insertion Sort)


[Sample Code](https://github.com/pedrovgs/Algorithms/blob/master/src/main/java/com/github/pedrovgs/problem76/InsertionSort.java) : 





### Merge sort 


**Definition**

A divide and conquer algorithm.

Recursively divides entire array by half into subsets until the subset is one, the base case.
Once the base case is reached results are returned and sorted ascending left to right.
Recursive calls are returned and the sorts double in size until the entire array is sorted.

**What you need to know**

This is one of the fundamental sorting algorithms.

It is used in many big data tools including spark

Know that it divides all the data into as small possible sets then compares them.

**Time Complexity**

Worst Case: O(n log n)

Average Case: O(n log n)

Best Case: O(n)

**Space Complexity**

Worst Case: O(1)


**Visualization**


![](https://camo.githubusercontent.com/c7341d8fcc839cb57614e40f99535fa3b7fc35496fb58deac8169e361c8a626c/68747470733a2f2f75706c6f61642e77696b696d656469612e6f72672f77696b6970656469612f636f6d6d6f6e732f7468756d622f652f65362f4d657267655f736f72745f616c676f726974686d5f6469616772616d2e7376672f34303070782d4d657267655f736f72745f616c676f726974686d5f6469616772616d2e7376672e706e67)


Sample code :  https://github.com/joeyajames/Java/blob/master/mergeSort.java 


###  Quick Sort 


**Definition**

A divide and conquer algorithm
* Partitions entire data set in half by selecting a random pivot element and putting all smaller elements to the left of the element and larger ones to the right.
* It repeats this process on the left side until it is comparing only two elements at which point the left side is sorted.
* When the left side is finished sorting it performs the same operation on the right side.
* Computer architecture favors the quicksort process.
* Changes the array in place.
What you need to know
While it has the same Big O as (or worse in some cases) many other sorting algorithms it is often faster in practice than many other sorting algorithms, such as merge sort.
Time Complexity
Worst Case: O(n^2)
Average Case: O(n log n)
Best Case: O(n log n)
Space Complexity
Worst Case: O(log n)
Visualization
#
## 2. Search Algorithm 
> *  