---
tags:
  - adapter-layer
  - module
---

# Overview
## Folder / Module Structure
- root
	- [[adapter_model module| model]]
		- mod.rs
		- [[adapter_model_view module| view]]
			- mod.rs
			- entity.1
			- entity.2
			- ...
			- entity.N
		- [[adapter_model_input module| input]]
			- mod.rs
			- entity.1
			- entity.2
			- ...
			- entity.N
	- [[adapter_model_boundary module| boundary]]
		- mod.rs
		- concrete-boundary.1
		- concrete-boundary.1
		- ...
		- concrete-boundary.N
	- [[adapter_controller module| controller]]
		- mod.rs
	- api.rs - defines the generic API
	- db.rs - defines the Db trait
	- mod.rs