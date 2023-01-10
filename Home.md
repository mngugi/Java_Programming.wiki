Welcome to the Learn-Java- wiki!
### Arr.java
**Code:**
```java
import java.util.Arrays;


public class Main {
        public static void main(String[] args){
        
        int[] nums = new int[5];
        nums[0] = 100;
        nums[1] = 200;
        nums[2] = 400;
        nums[3] = 1100;
        nums[4] = 700;
        
        System.out.println(Arrays.toString(nums));
        
        
        }


}

```

This code creates an array of integers with a length of 5, and assigns values to each element in the array. The values are 100, 200, 400, 1100, and 700, respectively. The Arrays.toString() method is then used to print the contents of the array in a string format.

When you run the program, it will output the following:

`[100, 200, 400, 1100, 700]`

You can use the Arrays.sort(nums) method to sort the elements of the array in ascending order and then you can use Arrays.toString(nums) to print the sorted array.

`Arrays.sort(nums);`
`System.out.println(Arrays.toString(nums));`

After sorting the array, it will output the following:

`[100, 200, 400, 700, 1100]`