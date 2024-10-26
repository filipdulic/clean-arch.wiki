[//]: # (---)
[//]: # (tags:)
[//]: # (  - layer)
[//]: # (  - adapter-layer)
[//]: # (---)
# Overview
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
// use crate::application::usecase::Usecase;
pub trait Usecase {
    type Request;
    type Response;
    type Error;
    fn exec(&self, req: Self::Request) -> Result<Self::Response, Self::Error>;
}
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

pub struct Input {
    id: String,
    email: String,
    username: String,
    password: String,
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

pub struct Controller<'d, 'b, D, B> {
    db: &'d D,
    boundry: &'b B,
}

impl<'d, 'b, D, B> Controller<'d, 'b, D, B>
where
    D: repo::user::Repo,
    B: Boundry<usecase::user::delete::Delete<'d, D>>
        + Boundry<usecase::user::update::Update<'d, D>>,
{
    pub const fn new(db: &'d D, boundry: &'b B) -> Self {
        Self { db, boundry }
    }

    pub fn delete_user(
        &self,
        input: <B as Ingester<usecase::user::delete::Delete<'d, D>>>::InputModel,
    ) -> <B as Presenter<usecase::user::delete::Delete<'d, D>>>::ViewModel {
        let req =
            <B as Ingester<usecase::user::delete::Delete<'d, D>>>::ingest(self.boundry, input);
        let interactor = usecase::user::delete::Delete::new(self.db);
        // TODO: figure out parse error mappint to viewModel better.
        let res = match req {
            Ok(req) => interactor.exec(req),
            Err(_) => Err(usecase::user::delete::Error::NotFound),
        };
        <B as Presenter<usecase::user::delete::Delete<'d, D>>>::present(self.boundry, res)
    }
    pub fn update_user(
        &self,
        input: <B as Ingester<usecase::user::update::Update<'d, D>>>::InputModel,
    ) -> <B as Presenter<usecase::user::update::Update<'d, D>>>::ViewModel {
        let req =
            <B as Ingester<usecase::user::update::Update<'d, D>>>::ingest(self.boundry, input);
        let interactor = usecase::user::update::Update::new(self.db);
        let res = match req {
            Ok(req) => interactor.exec(req),
            Err(_) => Err(usecase::user::update::Error::Repo),
        };
        <B as Presenter<usecase::user::update::Update<'d, D>>>::present(self.boundry, res)
    }
}

pub struct API<'d, D, B> {
    db: &'d D,
    boundry: B,
}

impl<'d, D, B> API<'d, D, B>
where
    D: repo::user::Repo + repo::signup_process::Repo + 'd,
    B: Boundry<usecase::user::delete::Delete<'d, D>>
        + Boundry<usecase::user::update::Update<'d, D>>,
{
    pub const fn new(db: &'d D, boundry: B) -> Self {
        Self { db, boundry }
    }
    pub fn user_controller(&self) -> Controller<'d, '_, D, B> {
        Controller::new(self.db, &self.boundry)
    }
}

use crate::db::json_file::JsonFile;

pub struct JsonFileApi<'d> {
    db: &'d JsonFile,
}
impl<'d> JsonFileApi<'d> {
    pub fn new(db: &'d JsonFile) -> Self {
        Self { db }
    }
    pub fn api(&self) -> API<'d, JsonFile, UserStringBoundry> {
        API::new(self.db, UserStringBoundry)
    }
}

```