## Quicksort

```
void quicksort (int A[], int first, int last) {
  if (first < last) {
    int pivotIndex=first;
    pivotIndex= partition( A, first, last); // update pivotIndex
    quicksort(A, first, pivotIndex-1);
    quicksort(A, pivotIndex +1, last);
  }
}
```

```
while (FirstUnknown <= last) {

// INVARIANT: The items in myArray[first+1..LastS1]
		  // are all strictly less than p, 
		  // and the items in myArray[LastS1+1.. FirstUnknown-1] are at least p.
  if (A[FirstUnknown] < p) { // Case: need to add to S1
    LastS1++;  // Increment LastS1
    temp= A[FirstUnknown]; 
    A[FirstUnknown]= A[LastS1];
    A[LastS1]= temp;
    FirstUnknown++;
  }
  else {
    FirstUnknown++;
  } // Case: Need to add to S2
}
```
Invariant:
```
     |        < p           |          <= p          |                    |
   first+1            lastS1 lastS1+1                 FirstUnknown    last
```