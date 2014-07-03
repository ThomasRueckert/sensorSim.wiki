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