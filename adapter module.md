---
tags:
  - adapter-layer
  - module
---

# Overview
## Folder / Module Structure
- root
	- [ model](adapter_model%20module)
		- mod.rs
		- [ view](adapter_model_view%20module)
			- mod.rs
			- entity.1
			- entity.2
			- ...
			- entity.N
		- [ input](adapter_model_input%20module)
			- mod.rs
			- entity.1
			- entity.2
			- ...
			- entity.N
	- [ boundary](adapter_model_boundary%20module)
		- mod.rs
		- concrete-boundary.1
		- concrete-boundary.1
		- ...
		- concrete-boundary.N
	- [ controller](adapter_controller%20module)
		- mod.rs
	- api.rs - defines the generic API
	- db.rs - defines the Db trait
	- mod.rs