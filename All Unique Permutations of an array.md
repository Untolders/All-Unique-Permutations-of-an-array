Given an array arr[] that may contain duplicates. Find all possible distinct permutations of the array in sorted order.
Note: A sequence A is greater than sequence B if there is an index i for which Aj = Bj for all j<i and Ai > Bi.

Examples:
```
Input: arr[] = [1, 3, 3]
Output: [[1, 3, 3], [3, 1, 3], [3, 3, 1]]
Explanation: These are the only possible distinct permutations for the given array.

```

```
Input: arr[] = [2, 3]
Output: [[2, 3], [3, 2]]
Explanation: These are the only possible distinct permutations for the given array.

```
Constraints:
1 ≤ arr.size() ≤ 9


```cpp
class Solution {
  public:
    vector<vector<int>> ans;
  vector<int> path;
  void backtrack(map<int,int> &mp, int n){
      if(path.size()==n) {
          ans.push_back(path);
          return;
      }
      for(auto it:mp){
          int num = it.first;
          int freq = it.second;
          if(freq>0){
              path.push_back(num);
              mp[num]--;
              backtrack(mp,n);
              mp[num]++;
              path.pop_back();
          }
      }
  }
    vector<vector<int>> uniquePerms(vector<int>& arr) {
        map<int,int> mp;
        for(auto it:arr) mp[it]++;
        backtrack(mp,arr.size());
        return ans;
        

    
    }
};


```
