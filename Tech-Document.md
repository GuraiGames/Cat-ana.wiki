This is the Tech Document for the production of the mobile videogame **Cat-ana**, where code conventions and style, project organization, software versions, branching policy, performance budget and UML, will be shared and explained, to guarantee a **nice and healty** production.  

## Code Style
To ensure **consistency**, better **understanding of the code** and **easy expansion**, our project is going  to grow using the following code guidelines:

### Inicialization
All variables have to be created on the bottom of the script class (or struct), even if it's a Monobehaviour or a custom one, and must be written with it's accessibility (public, protected or private). Also, variables should be inicialized when possible, when they are defined. (Exception: when the value has to be set on the Inspector) 

```C#
public class Script : MonoBehaviour
{
    // That's bad
    float badFloat;

    void Start ()
    {
        //..
    }
	
    void Update ()
    {
	//..	
    }

    // That's good
    [SerializeField] 
    private int       nice_serialized_int;
    
    public string     nice_string = "null";
    public int        nice_int = 0;
    private bool      nice_bool = false;
    private enum_type nice_enum = enum_type::null;
    public Vector3    nice_vector3 = new Vector3(0, 0, 0);
}
```
Info about **serialize field** [here](https://forum.unity3d.com/threads/when-to-use-serializefield-and-why.184687).

### Comments and code structure
Since Unity code can become very messy or non intuitive in some cases, it's important to keep the code well comented, to make the life easier to everyone. Comments should be used to **explain pieces of code that are doing a defined task**, or in any part that could be **hard to understand**.

```C#
// This function is doing something
void Function();
```

When coding, it's also mandatory to **use spacing**, for easy code readability and **avoid visual saturation**.

**This is bad:**  
```C++ 
if (LookForTarget()) PathToTarget();
if (base_path_index < base_path.size()) {
iPoint map_pos = App->map->WorldToMap(GetPos().x, GetPos().y);
if (map_pos.DistanceTo(base_path.at(base_path_index)) < 2)
move_state = Move_FollowBasePath;
}
```
**This is good:**  
```C++ 
if (LookForTarget())
    PathToTarget();

if (base_path_index < base_path.size()) 
{
    iPoint map_pos = App->map->WorldToMap(GetPos().x, GetPos().y);

    if (map_pos.DistanceTo(base_path.at(base_path_index)) < 2)
        move_state = Move_FollowBasePath;
}
```

### Brackets
It's obliged to place brackets down the function/loop/... to improve readability and indentation visualization, to easly define code blocks. 
```C# 
void GoodBrackets
{
   ...
}
```
### Naming conventions
Basic variables should be created using lowercase and **underscore between words**.
```C#
int good_name; 
```
The variable name should explain **in the minimum amount of words**, what is it's **function** or **what is it doing**. This is extrapolable to all code naming.

### Enums
Enum name and variables will also be named using lowercase and underscore between words.
On every enum, it's mandatory to **create a null variable** that will reference nothing and will be used for initialization.
```C#
enum good_enum
{
    null,
    variable1,
    variable2,
    variable3,
} 
``` 
In the moment that in the code we need to use an enum variable, it must be done always **using namespace definition** to **avoid name collisions**.
```C#
good_enum::variable1;
``` 

### Classes and Structs
Classes and structs naming should be done using **uppercase for the first letter of each word**, and **no spacings**.
```C++
class GoodClass;
struct GoodStruct;
```
It's important not to use classes when we don't need any variable private or any type of inheritance.
Also, name variables on structs and classes should be placed **at the same distance**.

```C#
class GoodClass
{
   private int         i = 0;
   private list<Class> my_list;
   private float       f = 0.0f
}
```

### Functions
Functions will be named as classes: **uppercase for the first letter of each word**, and **no spacings**.
```C#
void GoodFunction();
```