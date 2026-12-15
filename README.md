# generate_actix_response

Build Actix Web 4 JSON responses with a matching HTTP status and JSON `status` field. This crate owns the response type, so handlers can share one envelope without depending on an application's models crate.

## Install

The `main` branch provides version `0.1.0` for Actix Web 4. It has no default features and requires no database backend. This crate is unpublished. Use the Git dependency below, or use `{ path = "../generate_actix_response" }` from a sibling crate.

```toml
[dependencies]
generate_actix_response = { git = "https://github.com/Reman-Hogbisz/generate_actix_response", branch = "main" }
```

The macros work if you rename the dependency. They resolve Actix and the envelope internally. Add `actix-web = "4"` if your code names Actix types directly, and use Serde's `Serialize` derive for your own payload structs. Enable `features = ["utoipa"]` on this dependency for OpenAPI schemas.

## Return JSON

```rust
use generate_actix_response::{
    generate_not_found_json_response_with_message, generate_ok_json_response,
};

let found = generate_ok_json_response!(vec!["hello"]);
assert_eq!(found.status().as_u16(), 200);
// {"status":200,"message":"OK","data":["hello"]}

let missing = generate_not_found_json_response_with_message!("Record missing");
assert_eq!(missing.status().as_u16(), 404);
// {"status":404,"message":"Record missing"}
```

The [status table](src/status_code.rs) defines each macro's name and default message. Substitute a name such as `created`, `not_found` or `internal_server_error` for `ok` below.

| Call | Message | JSON `data` |
| --- | --- | --- |
| `generate_ok_json_response!()` | `"OK"` | Omitted |
| `generate_ok_json_response!(value)` | `"OK"` | `value` |
| `generate_ok_json_response_with_message!("Saved")` | `"Saved"` | Omitted |
| `generate_ok_json_response_with_message!("Saved", value)` | `"Saved"` | `value` |

A single string passed to `generate_ok_json_response!` becomes **data**. To change the message, use the `_with_message!` form. The envelope is [`StandardResponse<T>`](src/lib.rs) with public fields `status: i32`, `message: String` and `data: Option<T>`. Omitting the payload produces `StandardResponse<()>` with `data: None`. Passing `None::<String>` as a payload produces `"data": null`.

## Choose a numeric status or add headers

Both macros below accept `(status)`, `(status, message)` or `(status, message, data)`. A status alone uses the canonical reason or `"Unknown"`.

- `make_json_response!` returns an Actix `HttpResponse`. JSON payloads must implement `serde::Serialize`.
- `generate_response_content!` returns `(StatusCode, StandardResponse<T>)`. Use it to add headers before serializing the body. Constructing the tuple requires no serialization bound.

Use a `u16` constant expression in `100..=999`, including an unsuffixed literal. Runtime statuses and negative, overflowing or out-of-range literals fail to compile. Messages and payloads can be runtime expressions and are evaluated once.

## Return a response from a handler

When a handler returns `Result<HttpResponse, E>`, wrap the response in `Ok`
and use `?` for errors that the caller should handle. These examples use
`actix-web = "4"` as a direct dependency.

```rust
use actix_web::{Error, HttpResponse};
use generate_actix_response::generate_created_json_response;

fn created(book: Result<String, Error>) -> Result<HttpResponse, Error> {
    let title = book?;
    Ok(generate_created_json_response!(title))
}

let response = created(Ok("The Orchard".into())).unwrap();
assert_eq!(response.status().as_u16(), 201);
```

## Set a header before sending JSON

Build the status and envelope together, then customize the Actix response.
The status code passed to `build` matches the one serialized in the body.

```rust
use actix_web::HttpResponse;
use generate_actix_response::generate_response_content;

let (code, body) = generate_response_content!(200, "OK", vec!["The Orchard"]);
let response = HttpResponse::build(code)
    .insert_header(("Cache-Control", "no-store"))
    .json(body);

assert_eq!(response.headers().get("Cache-Control").unwrap(), "no-store");
```

## Validate

```sh
cargo fmt --all -- --check
cargo build --locked --all-features
cargo test --locked
cargo test --locked --all-features
cargo clippy --locked --all-targets --all-features -- -D warnings
cargo run --locked --manifest-path tests/renamed/Cargo.toml
```
