#Welcome to the ProgrammingPearls wiki!

###Column 1.
知道固定位數Interger, 用bit來表達各個位數, 節省空間

###Column 2.
**Q: sequential file that contains 4 billion 32-bit integers in random order, find the missing one**
####Solution 1 (with ample memory)
2^32 = 4,294,967,296
to represent it in bitmap, dedicate 536,870,912 8 -bit bytes. 
####Solution 2 (binary search thinking)
with two counters to count the number above midPoint and below midPoint. 
**Q: rotate two segments in an array, abcdefg => defgabc
####Solution: simplify the question and let array to be two segments, ab, have a reverse function, reverse(i, j)
reverse(0, i-1) => cbadefg
reverse(i, n-1) => cbagfed
reverse(0, n-1) => defgabc

