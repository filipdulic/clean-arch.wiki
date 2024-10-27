[//]: # (---)
[//]: # (tags:)
[//]: # (  - layer)
[//]: # (  - adapter-layer)
[//]: # (---)
# Overview
aSasaSasASsSsa saSSSSAsaSsSsaS aSasaSasASsSsa saSSSSAsaSsSsaS aSasaSasASsSsa saSSSSAsaSsSsaS aSasaSasASsSsa saSSSSAsaSsSsaS
## Folder / Module Structure
- [ adapter](adapter%20module)
	- [ model](adapter_model%20module)
		- mod.rs
		- [ view](adapter_model_view%20module)
			- mod.rs
			- entity
		- [ input](adapter_model_input%20module)
			- mod.rs
			- entity
	- [ boundary](adapter_model_boundary%20module)
		- mod.rs
		- concrete-boundary.rs
	- [ controller](adapter_controller%20module)
		- mod.rs
		- entity
	- api.rs - defines the generic API
	- db.rs - defines the Db trait
	- mod.rs

## Code
```rust
// application/usecase/mod.rs
pub trait Usecase {
    type Request;
    type Response;
    type Error;
    fn exec(&self, req: Self::Request) -> Result<Self::Response, Self::Error>;
}
```

```rust
// adapter/boundry/mod.rs
pub trait Ingester<D: Usecase> {
    type InputModel;
    type ParseError;
    fn ingest(&self, input: Self::InputModel) -> Result<D::Request, Self::ParseError>;
}

pub trait Presenter<D: Usecase> {
    type ViewModel;
    fn present(&self, data: Result<D::Response, D::Error>) -> Self::ViewModel;
}

pub trait Boundry<U: Usecase>: Ingester<U> + Presenter<U> {}
```


```rust
// application/usecase/user/delete.rs
impl<'d, D> Usecase for usecase::user::delete::Delete<'d, D>
where
    D: repo::user::Repo,
{
    type Request = usecase::user::delete::Request;
    type Response = usecase::user::delete::Response;
    type Error = usecase::user::delete::Error;
    fn exec(&self, req: Self::Request) -> Result<Self::Response, Self::Error> {
        self.exec(req)
    }
}
```

```rust
// application/usecase/user/update.rs
impl<'d, D> Usecase for usecase::user::update::Update<'d, D>
where
    D: repo::user::Repo,
{
    type Request = usecase::user::update::Request;
    type Response = usecase::user::update::Response;
    type Error = usecase::user::update::Error;
    fn exec(&self, req: Self::Request) -> Result<Self::Response, Self::Error> {
        self.exec(req)
    }
}
```

```rust
// adapter/model/input/user.rs
pub struct UserUpdateInput {
    id: String,
    email: String,
    username: String,
    password: String,
}
```

```rust
// adapter/boundry/string.rs
pub struct UserStringBoundry;

impl<'r, R> Ingester<usecase::user::delete::Delete<'r, R>> for UserStringBoundry
where
    R: repo::user::Repo,
{
    type InputModel = String;
    type ParseError = ();
    fn ingest(
        &self,
        input: Self::InputModel,
    ) -> Result<usecase::user::delete::Request, Self::ParseError> {
        uuid::Uuid::parse_str(&input)
            .map_err(|_| ())
            .map(|id| usecase::user::delete::Request { id: id.into() })
    }
}

impl<'r, R> Presenter<usecase::user::delete::Delete<'r, R>> for UserStringBoundry
where
    R: repo::user::Repo,
{
    type ViewModel = String;
    fn present(
        &self,
        data: Result<usecase::user::delete::Response, usecase::user::delete::Error>,
    ) -> Self::ViewModel {
        match data {
            Ok(_) => "Deleted User".to_string(),
            Err(_) => "Unable to delete user".to_string(),
        }
    }
}

impl<'r, R> Boundry<usecase::user::delete::Delete<'r, R>> for UserStringBoundry where
    R: repo::user::Repo
{
}

impl<'r, R> Ingester<usecase::user::update::Update<'r, R>> for UserStringBoundry
where
    R: repo::user::Repo,
{
    type InputModel = Input;
    type ParseError = ();
    fn ingest(
        &self,
        input: Self::InputModel,
    ) -> Result<usecase::user::update::Request, Self::ParseError> {
        uuid::Uuid::parse_str(&input.id)
            .map_err(|_| ())
            .map(|id| usecase::user::update::Request {
                id: id.into(),
                email: input.email,
                username: input.username,
                password: input.password,
            })
    }
}

impl<'r, R> Presenter<usecase::user::update::Update<'r, R>> for UserStringBoundry
where
    R: repo::user::Repo,
{
    type ViewModel = String;
    fn present(
        &self,
        data: Result<usecase::user::update::Response, usecase::user::update::Error>,
    ) -> Self::ViewModel {
        match data {
            Ok(_) => "Updated User".to_string(),
            Err(_) => "Unable to update user".to_string(),
        }
    }
}

impl<'r, R> Boundry<usecase::user::update::Update<'r, R>> for UserStringBoundry where
    R: repo::user::Repo
{
}
```


```rust
// adapter/controller/mod.rs
pub struct Controller<'d, 'b, D, B> {
    db: &'d D,
    boundry: &'b B,
}
```

```rust
// adapter/controller/user.rs
use application::usecase::user::{
	delete::Delete,
	update::Update,
}

impl<'d, 'b, D, B> Controller<'d, 'b, D, B>
where
    D: repo::user::Repo,
    B: Boundry<Delete<'d, D>>
        + Boundry<Update<'d, D>>,
{
    pub const fn new(db: &'d D, boundry: &'b B) -> Self {
        Self { db, boundry }
    }

    pub fn delete_user(
        &self,
        input: <B as Ingester<Delete<'d, D>>>::InputModel,
    ) -> <B as Presenter<Delete<'d, D>>>::ViewModel {
        let req = <B as Ingester<Delete<'d, D>>>::ingest(self.boundry, input);
        let interactor = Delete::new(self.db);
        let res = match req {
            Ok(req) => interactor.exec(req),
            Err(_) => Err(model::Error::ParseError),
        };
        <B as Presenter<Delete<'d, D>>>::present(self.boundry, res)
    }
    pub fn update_user(
        &self,
        input: <B as Ingester<Update<'d, D>>>::InputModel,
    ) -> <B as Presenter<Update<'d, D>>>::ViewModel {
        let req =
            <B as Ingester<Update<'d, D>>>::ingest(self.boundry, input);
        let res = match req {
            Ok(req) => Update::new(self.db).exec(req),
            Err(_) => Err(model::Error::ParseError),
        };
        <B as Presenter<Update<'d, D>>>::present(self.boundry, res)
    }

	pub fn usecase<U:Usecase, >(&self, input: Ingester<U>::InputModel) -> P
	where P: Presenter<U>::ViewModel
	{
		let req = Ingester<U>::ingest(self.boundary, input);
		let res = match req {
			// new must be in usecae, or have exec accept db, and usecase be unit struct.
			Ok(req) => U::new(self.db).exec(req),
			Err(_) => Err(model::Error<U>)
		}
		Presenter<U>::present(self.boundery, res)
	}
}

```
