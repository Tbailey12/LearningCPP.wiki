##### Variables
|Code|Effect|
|----|-----|
|`int x`     | Declaration statement|
|`x = 5`     | Assignment statement|
|`int x = 5` | Copy initialization|
|`int x(5)`  | Direct initialization - *Preferred*|
|`int x{5}`  | Uniform initialization - Works for some types that direct doesn't|
|`int a,b`   |Define multiple variables at once|

###### Rules:  
* Variables should be as close to where they are used as possible
* Variables should be named like `myVariable`

|Category       | Type          | Size (bytes)  |
|:-------------  | :------------|:------:|
|Boolean        | bool          | 1 |
|Character      | char          | 1 |
|               | wchar_t       | 1 |
|               | char16_t      | 2 |
|               | char32_t      | 4 |
|Integer        | short         | 2 |
|               | int           | 2 |
|               | long          | 4 |
|               | long long     | 8 |
|Floating Point | float         | 4 |
|               | double        | 8 |
|               | long double   | 8 |
|Fixed width int| int8_t        | 1 |
|               | int16_t       | 2 |
|               | int32_t       | 4 |
|               | int64_t       | 8 |
For fixed width integers - `#include "stdint.h"`

`static_cast <new_type>(variable name)` - Change variable type