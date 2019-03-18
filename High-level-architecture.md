Sonatina will be a single Binary that includes several modules. The decision of have only one binary is to keep the framework simply to use, install and deploy. 

The modules are the following:

- **Sonatina Library**: implements all the logic and the management of Terraform library. Acts like a high level library that have the Terraform library embebed, adding features on top of it. 
- **Terraform Library**: original Terraform library from Hashicorp. It's really important not to modify Terrafom library in order to be able to update Terraform sources easily. 
- **Sonatina API**: REST API that allows to use Sonatina as a service. 
- **Sonatina CLI**: Another interface to use Sonatina locally.  

The binary is named `tina`, and will have three modes:

- **Local mode**: the binary acts as a CLI that executes Sonatina library locally. 
- **Service mode**: run a service with an API. 
- **Remote mode**: the binary acts as a CLI that communicates with a Sonatina in service mode. 
