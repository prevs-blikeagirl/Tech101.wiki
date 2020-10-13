Welcome to the Tech101 wiki! All my tech learnings.

# System Design
## Consistent hashing 

Consistent hashing is used in distributed systems like load balancers and distributed databases. The challenges are to always ensure adding or removing servers doesn't cause local caches to be invalidated. Also, it is important in distributed systems to ensure that there are no hot-spots with some servers doing all the work. 

Consistent hashing involves  - 
a) Hashing an input id (ex. request id) with any hash function and get a MOD to get a limiting number of values to map to a server.
b) We need a hashed ring of values less than 2 power n -1. We can take this to be the allocation ring for our requests. 
c) We now also hash our server ids and the resulting hashed values will give a placement on the ring above. 
d) To allow for hotspot handling, we need to have virtual servers also hashed and placed in the ring above. 
e) Any incoming requests are to be mapped in such a way that the requests identify nearest server id area by moving in clockwise direction.
f) Request may be served by virtual/real server and ensures that load is balanced.