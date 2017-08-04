**Service**  
-- Creating a service will create an endpoint for your pods  
-- Services can only run between ports ports 30000 - 32767, but you could change this behavior by adding --service-node-port-range= argument to the kube-apiserver (in the init script)  

**DNS**  
-- The DNS service can be used within pods to find other services running in the same cluster  
-- Multiple containers within 1 pod don't need this service, as they can contact each other directly  
-- To make DNS work, a pod will always need a service definition  
