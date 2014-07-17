# how to use XML support

## important functions

* function -> returns
* [parameter].xmlValue() -> cXMLElement*
* cXMLElement::getNodeValue() -> string
* [any-tag]->getChildren() -> cXMLElementList

## example

### inside the NED file:
<pre>
...
parameters:
    xml test = xmldoc("[path]/test.xml");
</pre>

> note: the path for the xml-file must be defined from the project-root, not from the position of the NED-file

### inside the c++ code

<pre>
// get the xml from the parameter, return type cXMLElement
cXMLElement *rootE = par("test").xmlValue(); 

// get the data inside the parent-/root-tag
EV &lt;&lt; rootE->getNodeValue() &lt;&lt; endl;

// get a vector (of type cXMLElement) with all childs of the root-tag
cXMLElementList nList = rootE->getChildren();

// again access the data from a child
EV &lt;&lt; nList[0]->getNodeValue() &lt;&lt; endl;
</pre>

# Example for inheritance

Both Sensor and a NIC have C-Code and NED-files, Sensor is a Module of the NIC (here called Node)

Some very important statements:
* inside the c-code
 * Register_Class([Classname]);
 * Define_Module([Classname]);
 * include the parent class inside the child class
* inside the NED files
 * import the package to include inside the NED file


### Sensor

Sensor.h:

<pre>
Class Sensor
{
    //some methods and members
}

Register_Class(Sensor);
Define_Module(Sensor);
</pre>

Sensor.ned:

<pre>
package sensor;

simple Sensor
{
    //some modules, params etc.
}
</pre>

### Node

Node.h:

<pre>
#include &lt;Sensor.h&gt;

Class Node
{
    //some methods and members
}

Register_Class(Node);
Define_Module(Node);
</pre>

Node.ned:

<pre>
package node;
import sensor;

simple Node
{
    //some modules, params etc.
    submodule:
        Sensor: Sensor {
            @display("p=140,310");
        }
}
</pre>