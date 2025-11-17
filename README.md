# ExcelsiorExamples

A simplified, educational version of the [Excelsior](https://github.com/mrGlasses/excelsior) microservice framework, demonstrating core concepts with minimal complexity.

## Overview

This repository showcases a bare-bones Axum-based microservice that captures the essence of Excelsior while being **even simpler** and easier to understand. Perfect for learning how to build production-ready REST APIs in Rust!

## Why Simpler?

While Excelsior is a full-featured microservice framework, ExcelsiorExamples strips away the complexity to focus on the fundamentals:

| Feature | Excelsior | MS2                                   |
|---------|-----------|---------------------------------------|
| **Project Structure** | Multi-crate workspace with domain-driven design | Single crate with minimal structure   |
| **Database Layer** | Full repository pattern with multiple entities | SQLx ready but no active DB queries   |
| **State Management** | Complex shared state with connection pools | Simple `AppState` with a single field |
| **Handlers** | Comprehensive CRUD operations | One simple handler returning JSON     |
| **Middleware** | Custom middleware, auth, validation | Just basic HTTP tracing               |
| **Configuration** | Advanced config with multiple environments | Simple `.env` with port configuration |
| **Error Handling** | Custom error types and comprehensive handling | Minimal error handling                |

## Project Structure

```
src/
├── main.rs              # Entry point, server setup
├── state.rs             # Application state (just a code field)
├── handlers/
│   ├── mod.rs
│   ├── simple_handler.rs    # Basic JSON response handler
│   └── outbound_handler.rs  # (unused in routes)
└── routes/
    └── mod.rs           # Single route definition
```

## Key Simplifications

### 1. **Minimal State**
```rust
#[derive(Clone)]
pub struct AppState {
    pub code: String,  // That's it!
}
```
No database pools, no complex shared resources—just the essentials.

### 2. **One Simple Route**
```rust
Router::new()
    .route("/pong", get(simple_handler::get_answer1))
    .with_state(state)
```
A single endpoint that demonstrates the request-response pattern.

### 3. **Straightforward Handler**
```rust
pub async fn get_answer1(State(_state): State<AppState>) -> Json<Message> {
    let mut msg = Message::default();
    msg.code = 200;
    msg.message_text = "Ladaradiradadada!".to_string();
    Json(msg)
}
```
No database queries, no complex business logic—just pure Axum handler basics.

### 4. **Clean Dependencies**
Only the essentials in `Cargo.toml`:
- `axum` - Web framework
- `tokio` - Async runtime
- `tower` & `tower-http` - Middleware
- `sqlx` - Database toolkit (ready to use, not actively used)
- `serde` & `serde_json` - Serialization
- `tracing` - Logging

## Getting Started

### Prerequisites
- Rust 1.70+ (2021 edition)
- A `.env` file with:
  ```
  MS_PORT=3000
  ```

### Run the Server

```bash
cargo run
```

The server will start on the port specified in your `.env` file.

### Test the Endpoint

```bash
curl http://localhost:3000/pong
```

Expected response:
```json
{
  "code": 200,
  "message_text": "Ladaradiradadada!"
}
```

## Learning Path

This project is perfect for:
1. **Understanding Axum basics** - See how routing, state, and handlers work together
2. **Grasping the microservice structure** - Learn the typical folder organization
3. **Preparing for Excelsior** - Build foundational knowledge before diving into the full framework
4. **Experimenting** - Add your own routes, handlers, and features incrementally

## Next Steps

Once you're comfortable with this example, you can:
- Add more routes and handlers
- Implement actual database operations with SQLx
- Add custom middleware for authentication or validation
- Introduce error handling with custom types
- Explore the full [Excelsior framework](https://github.com/mrGlasses/excelsior) for production patterns

## Why Axum?

Axum is a modern, ergonomic web framework built on:
- **Tower** - Modular middleware
- **Hyper** - Fast HTTP implementation
- **Tokio** - Powerful async runtime

It's type-safe, fast, and follows Rust's principles of zero-cost abstractions.

## License

This project follows the same license as specified in the [LICENSE](LICENSE) file.

## Acknowledgments

Inspired by [Excelsior](https://github.com/mrGlasses/excelsior) - A production-ready Rust microservice framework. Check it out for enterprise-grade patterns and best practices!

---

**Keep it simple, keep learning, excelsior!** 🚀

(Readme made by Copilot + Sonet 4.5 — it is 02:44 AM, and I'm a little burned out of the project)
