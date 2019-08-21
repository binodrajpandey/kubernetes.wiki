Containers expect configuration from 
- configuration files
- command line argument
- Environment

How does this configuration is handled inside the pods in the Kubernetes? 
Ans: using ConfigMap

- ConfigMap Stores configuration data as key-value pairs
- If there is any sensitive data in the configuration, then we need another type of object is called secret.
- We must create a ConfigMap before referencing it in a Pod spec.

