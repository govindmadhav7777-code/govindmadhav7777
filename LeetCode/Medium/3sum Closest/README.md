# 3sum Closest

| Field | Value |
|-------|-------|
| **Platform** | LeetCode |
| **Difficulty** | Medium |
| **Language** | cpp |
| **Solved On** | December 28, 2026 |
| **Link** | [View Problem](https://leetcode.com/problems/3sum-closest/) |
| **Runtime** | 8 ms |
| **Memory** | 14.2 MB |

## Approach

2 pointer 1 element at starting fix then we move i and j according to target 

##  Top Community Optimal Approach

<details>
<summary>Click to expand</summary>

**Title**: 2 WAYS || TO THE POINT EXPLANATION || JAVA C++ PYTHON
**Author**: [@Abhishekkant135](https://leetcode.com/Abhishekkant135/)
**Upvotes**: 120 👍
**Link**: [View Original Post](https://leetcode.com/problems/3sum-closest/solutions/5446457/)

---

# BOISS JUST UPVOTE , I WORK SO HARD WRITNG THIS OUT AND YOU SHAMELESS PEOPLE DONT EVEN LIKE THE POST . PLS UPVOTE IT.

### Approach 1: Sorting and Two Pointers
1. **Sort the array**.
2. **Iterate through the array** and use a **two-pointer technique** for each element to find the closest sum.
3. **Track the closest sum** encountered.

### Python Solution (Approach 1):
```python
class Solution(object):
    def threeSumClosest(self, nums, target):
        """
        :type nums: List[int]
        :type target: int
        :rtype: int
        """
        nums.sort()
        closest_sum = float(\'inf\')
        
        for i in range(len(nums) - 2):
            left, right = i + 1, len(nums) - 1
            while left < right:
                current_sum = nums[i] + nums[left] + nums[right]
                if abs(current_sum - target) < abs(closest_sum - target):
                    closest_sum = current_sum
                if current_sum < target:
                    left += 1
                elif current_sum > target:
                    right -= 1
                else:
                    return current_sum
        
        return closest_sum
```

### C++ Solution (Approach 1):
```cpp
class Solution {
public:
    int threeSumClosest(vector<int>& nums, int target) {
        sort(nums.begin(), nums.end());
        int closest_sum = INT_MAX / 2;  // A large value but not overflow
        
        for (int i = 0; i < nums.size() - 2; ++i) {
            int left = i + 1, right = nums.size() - 1;
            while (left < right) {
                int current_sum = nums[i] + nums[left] + nums[right];
                if (abs(current_sum - target) < abs(closest_sum - target)) {
                    closest_sum = current_sum;
                }
                if (current_sum < target) {
                    ++left;
                } else if (current_sum > target) {
                    --right;
                } else {
                    return current_sum;
                }
            }
        }
        
        return closest_sum;
    }
};
```

### Java Solution (Approach 1):
```java
class Solution {
    public int threeSumClosest(int[] nums, int target) {
        Arrays.sort(nums);
        int closest_sum = Integer.MAX_VALUE / 2;  // A large value but not overflow
        
        for (int i = 0; i < nums.length - 2; ++i) {
            int left = i + 1, right = nums.length - 1;
            while (left < right) {
                int current_sum = nums[i] + nums[left] + nums[right];
                if (Math.abs(current_sum - target) < Math.abs(closest_sum - target)) {
                    closest_sum = current_sum;
                }
                if (current_sum < target) {
                    ++left;
                } else if (current_sum > target) {
                    --right;
                } else {
                    return current_sum;
                }
            }
        }
        
        return closest_sum;
    }
}
```

### Approach 2: Brute Force
1. **Iterate through all possible triplets** in the array.
2. **Calculate the sum** for each triplet.
3. **Track the closest sum** to the target.

### Python Solution (Approach 2):
```python
class Solution(object):
    def threeSumClosest(self, nums, target):
        """
        :type nums: List[int]
        :type target: int
        :rtype: int
        """
        closest_sum = float(\'inf\')
        for i in range(len(nums) - 2):
            for j in range(i + 1, len(nums) - 1):
                for k in range(j + 1, len(nums)):
                    current_sum = nums[i] + nums[j] + nums[k]
                    if abs(current_sum - target) < abs(closest_sum - target):
                        closest_sum = current_sum
        return closest_sum
```

### C++ Solution (Approach 2):
```cpp
class Solution {
public:
    int threeSumClosest(vector<int>& nums, int target) {
        int closest_sum = INT_MAX / 2;  // A large value but not overflow
        
        for (int i = 0; i < nums.size() - 2; ++i) {
            for (int j = i + 1; j < nums.size() - 1; ++j) {
                for (int k = j + 1; k < nums.size(); ++k) {
                    int current_sum = nums[i] + nums[j] + nums[k];
                    if (abs(current_sum - target) < abs(closest_sum - target)) {
                        closest_sum = current_sum;
                    }
                }
            }
        }
        
        return closest_sum;
    }
};
```

### Java Solution (Approach 2):
```java
class Solution {
    public int threeSumClosest(int[] nums, int target) {
        int closest_sum = Integer.MAX_VALUE / 2;  // A large value but not overflow
        
        for (int i = 0; i < nums.length - 2; ++i) {
            for (int j = i + 1; j < nums.length - 1; ++j) {
                for (int k = j + 1; k < nums.length; ++k) {
                    int current_sum = nums[i] + nums[j] + nums[k];
                    if (Math.abs(current_sum - target) < Math.abs(closest_sum - target)) {
                        closest_sum = current_sum;
                    }
                }
            }
        }
        
        return closest_sum;
    }
}
```

### Explanation:

#### Approach 1:
- **Sorting**: Helps to efficiently find the closest sum using two pointers.
- **Two Pointers**: Allows narrowing down the search space for each element efficiently.

**Time Complexity**: O(n^2) due to the nested loops after sorting.
**Space Complexity**: O(1) as it only requires a few extra variables.

#### Approach 2:
- **Brute Force**: Checks all possible combinations of triplets.

**Time Complexity**: O(n^3) due to the triple nested loops.
**Space Complexity**: O(1) as it only requires a few extra variables.

Both approaches will provide the same correct result, but Approach 1 is significantly more efficient.

</details>
