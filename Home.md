Welcome actually wrote a Mesos discovery with an early version of Lokate (called something else and internal). 
When we refactored and came up with the URI only approach, we dropped Mesos discovery as we stopped using it.
Now we need it again. We were using mesos-consul and then doing DNS SRV records for service discovery. Then we switched to a new platform and decided not to use mesos-consul (for now anyway), and then ran into this (issue with mesos-dns)[https://github.com/mesosphere/mesos-dns/issues/458]. 

Marathon documents its REST API (here - marathon REST API)[https://mesosphere.github.io/marathon/docs/rest-api.html]. 

