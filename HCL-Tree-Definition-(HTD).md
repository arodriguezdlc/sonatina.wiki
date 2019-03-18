Sonatina uses a tree structure to organice the HCL code. It's called HCL. All resources declared using HCL must use this structure in order to allow Sonatina to work.
 
Tree is shown below:

```
HTD
├── modules
├── root
│   ├── global
│   └── tenant
└── variables
    ├── configurable
    ├── flavour
    └── static
```

- **modules**: where to save terraform modules that will be used from the root (also called main) module. 
- **root**: TODO
- **variables**: TODO
