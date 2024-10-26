[//]: # (---)
[//]: # (tags:)
[//]: # (  - cog)
[//]: # (  - draft)
[//]: # (---)
## Overview
Boundaries are the input and output serialization/deserialization boundaries of the API. This is where the implementation for conversion between usecase Request/Result<Response, Error> and input and output serialization objects..
## Implementation Types

### String
#### [[json-boundary|JSON boundary]]
#### [[toml-boundary|TOML boundary]]
### Binary
#### [[protobuf-boundary|protobuf boundary]]
## Folder Structure
- Boundary
	- root
		- Contains
			- Unified Generic Error Type:
				- Error<T> 
			- Unified Generic Response Type
				- Response<T>
			- Generalized Generic Result Type
				- Result<Response<T>, Error<D>>
	- Domain
		- Contains
			- Entities - domain entities get converted into these. which then get converted into Unified Response/Result/Error inside the presenter,
			- Ids
		- Usage:
			- Read
			- Delete
			- Id only requests
	- usecase/
		- Contains
			- Request
			- Error
		- Usage:
			- Update
			- Create
## Layer Conversion Flow
- infrastructure (infra_request_input(HTTP) -> infra_request_output(json))
	- adapter (infra_output -> usecase: :Request)
		- application (usecase: :Request -> domain: :{id, model}
			- domain....
		- application (domain: :{id, model} -> usecase: :Result)
	- adapter usecase: :Result -> infra_response_input(json)
	- infra_response_input - Present<adapter::model::app::<usecase>::Result>>::ViewModel
	- From<Result> for ViewModel
- infrastructure: infra_response_input -> infra_response_output(HTTP)
- usecase: :Request wraps domain: :value_objects
- usecase: :Response wraps domain: :{model, value_object}