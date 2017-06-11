This is the Tech Document for the production of the mobile videogame **Cat-ana**, where code conventions and style, project organization, software versions, branching policy, performance budget and UML, will be shared and explained, to guarantee a **nice and healty** production.  

## Code Style
To ensure **consistency**, better **understanding of the code** and **easy expansion**, our project is going  to grow using the following code guidelines:

### Inicialization
All variables have to be created on the bottom of the script class, as much as it is a Monobehaviour or a custom one, and must be written with it's accessibility (public, protected or private). Also, variables should be inicialized when possible, when they are defined. (Exception: when the value has to be set on the Inspector) 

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