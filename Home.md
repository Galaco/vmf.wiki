# vmf

## What is this?
vmf is a library written in golang for parsing Valve' Hammer map files (vmf = **V**alve **M**ap **F**ormat). It builds a node tree for all entries in the file, consisting of KeyValue pairs, where key is a string, and value is a []Node or a []string.

Note this does not transform properties to internal types. e.g. an `origin` property of `[255 128 128]` will be treated as a string, and not converted to its Vector3 representation. Transformation of a property to it's internal type is beyond the scope of this library; and should be handled elsewhere.

## How easy is it to use?
### From a .vmf file
```
package main

import (
    "fmt"
    "github.com/galaco/vmf"
)

func main() {
	file,_ := os.Open("de_dust2.vmf")

	reader := vmf.NewReader(file)
	f,_ := reader.Read()

	fmt.Println(f.Entities.GetChildrenOfType("entity")[0].GetProperty("classname"))
	fmt.Println(f.Entities.GetChildrenOfType("entity")[0].GetChildrenOfType("solid"))
}
```