#### get modules fields

<pre>

cClassDescriptor* thisDescr = cClassDescriptor::getDescriptorFor(this);
int count = thisDescr->getFieldCount(this);

for ( int i = 0; i &lt; count; i++) {
    std::stringstream s;
    //i = 17: displaystring
    s &lt;&lt; i &lt;&lt;" " &lt;&lt; thisDescr->getFieldName(this, i) &lt;&lt; " " &lt;&lt; thisDescr->getFieldAsString(this, i, 0);
    s &lt;&lt; i &lt;&lt; " " &lt;&lt; thisDescr->getFieldName(this, i);
    cMessage *mseg = new cMessage(s.str().c_str());
    send(mseg, "worldDataGate$o");
}
</pre>

#### simtime

##### get the sim time

<pre>simtime_t time = simTime();</pre>

##### schedule an event at a given time

<pre>scheduleAt(simTime()+delay, event);</pre>

#### get an instance of a global method (like any ComponentType)

##### Allgemein

<pre>
#include &lt;FindModule.h&gt;

[Classname]* testtype = FindModule&lt;[Classname]*&gt;::findSubModule(this);
</pre>

##### get the position of a node that uses mobility

<pre>
Coord* back;
//getPosition();
BasePhyLayer* phy = FindModule&lt;BasePhyLayer*&gt;::findSubModule(this);
ChannelMobilityPtrType pMobType = phy-&gt;getMobilityModule();
if(pMobType != NULL){
    back = new Coord(pMobType-&gt;getCurrentPosition());
}
</pre>

##### get the nodetype which subclass componenttype

<pre>
NodeType* testtype = FindModule&lt;NodeType*&gt;::findSubModule(this);
this-&gt;setComponentType(testtype);
</pre>

#### using the object  list of cmessage

##### adding object

<pre>
    cMessage *newmsg = new cMessage("any name");
    SimpleCoord *coord = new SimpleCoord("pos", position);
    newmsg-&gt;getParList().add(coord);
    send(newmsg, "toWorld$o");
</pre>

##### getting (and removing) objects

<pre>
    SimpleCoord *array = (SimpleCoord*) msg->getParList().remove("pos");
    //double x = par-&gt;x;
    //double y = par-&gt;y;
    string name = msg-&gt;getName();
    delete msg;
    delete array;
</pre>