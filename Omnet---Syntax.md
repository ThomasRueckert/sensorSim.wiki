## get modules fields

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

## get the simtime

<pre>simtime_t time = simTime();</pre>