# Use Case

## Client (guest) connects to host

### Initialization
client sends request<br/>
request contains:<br/>
=> destination<br/>
=> source<br/>
host receives request<br/>
host generates a high port<br/>
host creates an entity with the high port as identifier<br/>
entity starts listening to the high port<br/>
host creates an environment<br/>
environment contains<br/>
=> the added entity<br/>
=> entities, which the added entity is allowed to perceive (for now)<br/>
host may decide, which elements are enabled<br/>
host sends the response<br/>
response contains:<br/>
=> destination<br/>
=> source (with the new high port)<br/>
=> the new environment file<br/>
the client must update the enabled ones on its own and send the results to the host<br/>

### Process
client can receive every type of information, but<br/>
only can send information, he is allowed to<br/>
host can send every type of information, but<br/>
only can receive information he expects from the client<br/>

client updates the elements he is allowed to<br/>
client sends the informations of the elements to the host<br/>
host takes the informations and applys them to its own elements<br/>
host updates the elements, which the client is not allowed to<br/>
host sends the results to the client<br/>
client takes the informations and applys them to its own elements<br/>

host updates the entites, which the client is allowed to perceive<br/>
host sends the informations of the entity's elements, which the client is allowed to percieve, to the client<br/>
client receives the informations<br/>
client applys the informations to the entities and its elements<br/>

host removes an entity, which the client is allowed to perceive, form the list of entites,  which the client is allowed to perceive<br/>
host sends the remove request to the client<br/>
client receives the remove request<br/>
client removes the entity<br/>
(apply the same as for add)

This should define the network process completely