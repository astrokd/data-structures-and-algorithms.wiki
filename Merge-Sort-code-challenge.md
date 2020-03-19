```js
// CODE CHALLENGE 29 - KEVIN DREYER

//Write a function to implement a mergeSort

// PROBLEM DOMAIN

/* merge takes an array and sorts it in ascending order
 * 
 * [5,3,9,15,-2,3]
 */

// VISUALIZATION

/*
 * 5,3,9,15,-2,3
 * 
 * in mergeSort call
 * left 5,3,9,...
 * right ...15,-2,3
 * 						in mergeSort left
 * 						left 5,3
 * 						right 9
 * 											in mergeSort left
 * 											left 5
 * 											right 3
 * 												in sortArray array = 5,3,9,15,-2,3 left=5  right=3
 * 																lindex=0 rindex=0 parent=0
 * 																array[parent] = right[rindex]
 * 																rindex=1
 * 															parent=1
 * 						left undefined
 * 						right 9
 * 								in sortArray left=5,3 right=9
 * 										
 * left ...15,-2...
 * right ...3
 * 						left 15
 * 						right -2
 * 								in sortArray array = 3,5,9,15,-2,3 left=15 right=-1
 * 												lindex=0 rindex=0 parent=0
 * 												array[parent] = right[rindex]
 * 												rindex=1
 * 											parent=1
 * 						
 * 				
 * 											
 * 
 * /

// EDGE CASES

/*
 * positive and negitve nubers
 * Reverse sort array
 * non uniquei numbers
 * /

// BIG O

Time O(n*log(n))  
Space O(n)  in place

// ALGORITHM



// PSEUDOCODE

/*
 * function mergeSort (array)
 * 	n = array.length
 * 	
 * 	if n > 1
 * 		mid = n/2
 * 		left = splice (0, mid-1)
 * 		right = splice (mid, n)
 * 		// sort
 * 		
 * 		mergeSort (left)
 * 		mergeSort (right)
 *    sortArray (array, left, right)
 * 
 * function sortArray (arr, left, right)
 * 		lindex = 0
 * 		rindex = 0
 * 		parent = 0
 * 		while( lindex < left.length && rindex < right.length )
 * 			if left[lindex] < right[rindex]
 * 				arr[parent] = left[rindex]
 * 				lindex++
 * 			else 
 * 				arr[parent] = right[rindex]
 * 				rindex++
 * 			parent++
 * 
 * 		if (lindex === left.length)
 * 			while (rindex < right.length)
 * 				arr[parent] = right[rindex]
 * 				rindex++
 * 				parent++
 * 		else 
 * 				arr[parent] = right[lindex]
 * 				lindex++
 * 				parent++
 * 
 * /

// CODE


// TESTING
```

