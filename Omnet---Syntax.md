#### get modules fields

<pre>
cClassDescriptor* thisDescr = cClassDescriptor::getDescriptorFor(this);
int count = thisDescr->getFieldCount(this);

for ( int i = 0; i < count; i++) {
    std::stringstream s;
    //i = 17: displaystring
    s << i <<" " << thisDescr->getFieldName(this, i) << " " << thisDescr->getFieldAsString(this, i, 0);
    s << i << " " << thisDescr->getFieldName(this, i);
    cMessage *mseg = new cMessage(s.str().c_str());
    send(mseg, "worldDataGate$o");
}
</pre>

#### get the simtime

<pre>simtime_t time = simTime();</pre>

#### get an instance of a global method (like any ComponentType)

##### Allgemein

<pre>
#include <FindModule.h>

[Classname]* testtype = FindModule<[Classname]*>::findSubModule(this);
</pre>

##### get the position of a node that uses mobility

<pre>
Coord* back;
//getPosition();
BasePhyLayer* phy = FindModule<BasePhyLayer*>::findSubModule(this);
ChannelMobilityPtrType pMobType = phy->getMobilityModule();
if(pMobType != NULL){
    back = new Coord(pMobType->getCurrentPosition());
}
</pre>

##### get the nodetype which subclass componenttype

<pre>
NodeType* testtype = FindModule<NodeType*>::findSubModule(this);
this->setComponentType(testtype);
</pre>

#### using the object  list of cmessage

##### adding object

<pre>
    cMessage *newmsg = new cMessage("any name");
    SimpleCoord *coord = new SimpleCoord("pos", position);
    newmsg->getParList().add(coord);
    send(newmsg, "toWorld$o");
</pre>

##### getting (and removing) objects

<pre>
    SimpleCoord *array = (SimpleCoord*) msg->getParList().remove("pos");
    //double x = par->x;
    //double y = par->y;
    string name = msg->getName();
    delete msg;
    delete array;
</pre>