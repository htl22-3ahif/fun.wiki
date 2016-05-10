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
=> elements, which the client is authorized to update<br/>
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
can only send information it is authorized to send<br/>
host can send every type of information, but<br/>
can only receive information it expects from the client<br/>

client updates the elements it is allowed to<br/>
client sends the information of these elements to the host<br/>
host takes these information and applies them to its own elements<br/>
host updates the elements the client is not authorized to<br/>
host sends the results to the client<br/>
client takes the information and applies them to its own elements<br/>

host updates the entites the client is allowed to perceive<br/>
host sends the information of the entity's elements the client is allowed to percieve to the client<br/>
client receives the information<br/>
client applys the information to the entities and its elements<br/>

host removes an entity the client is allowed to perceive, forms the list of entites the client is allowed to perceive<br/>
host sends the remove request to the client<br/>
client receives the remove request<br/>
client removes the entity<br/>
(the same applies to adding)

This should specify the network process completely