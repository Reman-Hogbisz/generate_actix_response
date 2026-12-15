# Working with generate_actix_response

- Keep public examples self-contained. Use fictional data and omit consumer names, links, paths and business logic.
- For dependency setup, payload examples and numeric status limits, use the [usage guide](README.md).
- Check examples against Actix Web 4 with the default features and with `utoipa` enabled.
- For ordinary handlers, choose a status macro from [src/status_code.rs](src/status_code.rs). One argument is data unless the name ends in `_with_message`. For custom headers, use `generate_response_content!` and finish with `.json(body)`.
- When changing expansion in [src/lib.rs](src/lib.rs), resolve types and helper macros through `$crate`. Keep status validation at compile time, evaluate message and data once, and keep the envelope independent of application models.
- Cover HTTP status and serialized fields in [tests/responses.rs](tests/responses.rs). For status validation changes, include invalid forms in the compile-fail doctests. Run the [validation commands](README.md#validate), including the renamed dependency fixture, which has no direct Actix or Serde dependency.
