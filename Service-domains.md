Often services are designed to work in a cluster of services: in other words, Service A needs Service B and Service C to complete a task. In ServiceActor developer can put more than one service in a single domain or aggregate. Services that belong to the same aggregate share a single calling queue.

![Calling flow in service group without a domain](https://cdn-images-1.medium.com/max/1600/1*Ibt9wx-FydiOilhSpgE1iw.png)

![Calling flow in service domain](https://cdn-images-1.medium.com/max/1600/1*F0c9UbKnOAIMdQnGe8t_tA.png)

Linking more than one services in a single domain or aggregate is as simple as applying the ServiceDomain attribute to services interface.
