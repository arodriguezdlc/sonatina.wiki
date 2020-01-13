# Manager

`Sonatina` has a `Manager` interface, whose purpose is maintain a list of deployments and do some management operation over them. The `Manager` interface can be implemented by several structs, that can use different methods to save this deployment list. 

Each element of this list is a `DeploymentItem` (**NOT** a Deployment class), that contains minimal information required to generate a Deployment object. This information is the following: 

- **Name**: to identify the deployment
- **Code git repository**: git repo where is the terraform code that describes the infrastructure. 
- **Variables git repository**: git repo where deployment metadata, variables and state is saved and managed by sonatina. 

Manager initially must support the following basic operations: 
- List deployments managed by sonatina. 
- Add a new deployment. 
- Get deployment information.
- Get an instance of a deployment object.
- Remove a deployment

## Other requirements:
- Manager must be instantiated only once (as a singleton). 