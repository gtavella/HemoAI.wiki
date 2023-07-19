To find patterns in blood, I need specific algorithms. 

# Combination & permutation

|  Input    | In/out type             | Function name       | With what?         | Order matters?        | Output      |
| ------    |  --------               | --------            | --------           | --------              | --------    |
|  1 lst   |  Series or list         |  self_combine       |  itself            | no                    | ? 
|  1 lst   |  Series or list         |  self_permute       |  itself            | yes                   | ?
|  2 lst  |  Series or list         |  other_combine      |  other list        | no                    | ?
|  2 lst  |  Series or list         |  other_permute      |  other list        | yes                   | ?

Question: does element A combine with itself? Example: AA, BB, CC etc.

Examples.

**`fn self_combine(lst)`** \
`is <lst> a pandas Series or python list?` \
`<lst> contains A, B, C, D, E, F` \
`--> result:` \
`AA AB AC AD AE AF` \
`BB BC BD BE BF` \
`CC CD CE CF` \
`DD DE DF` \
`EE EF` \
`FF`


 **`fn self_permute(lst)`** \
`is <lst> a pandas Series or python list?` \
`<lst> contains A, B, C, D, E, F` \
`--> result:` \
`AA AB AC AD AE AF` \
`BA BB BC BD BE BF` \
`CA CB CC CD CE CF` \
`DA DB DC DD DE DF` \
`EA EB EC ED EE EF` \
`FA FB FC FD FE FF`


 **`fn other_combine(lst1, lst2)`** \
`is <lst1> and <lst2> pandas Series or python list?` \
`<lst1> contains A, B, C` \
`<lst2> contains D, E, F` \
`--> result:` \
`AD AE AF` \
`BD BE BF` \
`CD CE CF`



 **`fn other_permute(lst1, lst2)`** \
`is <lst1> and <lst2> pandas Series or python list?` \
`<lst1> contains A, B, C` \
`<lst2> contains D, E, F` \
`--> result:` \
`AD AE AF` \
`BD BE BF` \
`CD CE CF` \
`DA DB DC` \
`EA EB EC` \
`FA FB FC`