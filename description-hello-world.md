
_IGreeter.idl_
```
package example
{
    interface IGreeter
    {
        string Greet(string target);
    }
}
```

```bash
joint-gen -o Adapters.hpp IGreeter.idl
```

_component/\_\_init\_\_.py_
```
class Greeter(example_IGreeter):
    def Greet(target):
        return "Hello, {}!!!".format(target)
```

_component.jm_
```json
{
    "binding": "python",
    "module": "component"
}
```

_main.cpp_
```
#include "Adapters.hpp"

#include <iostream>

int main(int argc, const char** argv)
{
    using namespace joint;

    Module m(Manifest("component.jm"));
    example::IGreeter_Ptr greeter = m.GetRootObject<example::IGreeter>("GetGreeter");

    std::cout << greeter->Greet("World") << std::endl;

    return 0;
}
```

```bash
g++ -Ljoint -Ljoint-loader -o example main.cpp
```

```bash
>> ./example
Hello, World!!!
```