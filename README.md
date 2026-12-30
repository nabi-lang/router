<img src="https://raw.githubusercontent.com/nabi-lang/nabi/main/assets/icons/icon-512-transparent.png" alt="Nabi" width="96">

# router

[![CI](https://github.com/nabi-lang/router/actions/workflows/ci.yml/badge.svg)](https://github.com/nabi-lang/router/actions/workflows/ci.yml) [![packages.nabi-lang.org](https://img.shields.io/github/v/tag/nabi-lang/router?label=packages.nabi-lang.org&sort=semver)](https://packages.nabi-lang.org/packages/router) [![License: MIT OR Apache-2.0](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](#license)

Web services in Nabi, on the `http` package: routes with typed
parameters, queries, forms and JSON, middleware, errors as answers,
static files, signed-cookie sessions, CORS, body limits, request ids,
graceful shutdown, and tests that need no socket.

> [!WARNING]
> Sessions and HTTPS run on Nabi's own cryptography, which is experimental
> and has not been audited. Put a proxy that does TLS in front of a
> service that matters.

## Add it

```sh
nabi add router
nabi add router --features trace     # spans and metrics, with the trace package
```

Needs Nabi 0.2.17 or later.

## Usage

A handler is an `async fn` from a `Context` to a `Response`. What it
reads with `try` answers 400, 413 or 415 by itself when the client sent
something else.

```nabi norun
use router::{Context, Failure, Response, Router, fail};

#[derive(json::Json)]
struct User { id: i64; name: str; }

#[derive(json::Json)]
struct NewUser { name: str; }

async fn show(c: Context) throws (Failure) -> Response {
    let id: i64 = try c.param("id");
    if id != 7 { throw fail(404, "no such user"); }
    router::json(User { id: id, name: "ada" })
}

async fn create(c: Context) throws (Failure) -> Response {
    let u: NewUser = try await c.json();
    router::json(User { id: 8, name: u.name }, status: 201)
}

fn app() -> Router {
    Router::new()
        .get("/users/{id}", show)
        .post("/users", create)
}

async fn main() throws { try await app().serve("127.0.0.1:8080"); }
```

`serve` returns after Ctrl-C or SIGTERM, once the requests under way are
done. `Tester` calls the same app from a test, middleware, cookies and
all:

```nabi ignore
#[test]
fn shows_a_user() {
    let t = router::Tester::new(app());
    assert(try! task::block_on(t.get("/users/7")).json::<User>().name == "ada");
    assert(task::block_on(t.get("/users/8")).status == 404);
}
```

### State

Handlers are functions: give them what they need with a closure. A
`postgres::Pool`, an `Atomic` or a `Mutex` can be shared by every request.

```nabi
use router::{Context, Response, Router};

async fn count(c: Context, hits: Atomic<i64>) -> Response { Response::text(f"{hits.fetch_add(1) + 1}") }

let hits = Atomic::new(0i64);
let app = Router::new().get("/", |c: Context| count(c, hits));
assert(task::block_on(router::Tester::new(app).get("/")).text() == "1");
```

### Errors

`throw fail(status, message)` is an answer. A handler names the errors it
throws, `throws (Failure | PostgresError)`, and `on_error` says what those
of other packages mean:

```nabi ignore
Router::new()
    .post("/users", create)
    .on_error(|e| if e is PostgresError && e.is_unique_violation() { fail(409, "the name is taken") } else { none })
```

Anything else is logged through the `log` package with the request's id
and answered with a plain 500: its text never reaches the client.

### Middleware

Middleware gets the request and the rest of the way:

```nabi
use router::{Context, Next, Response, fail};

async fn members_only(c: Context, next: Next) -> Response {
    if c.session.get("user") is none { return fail(401, "log in first").response(c.id); }
    await next.run(c)
}
```

The first `with` is the outermost. `nest` puts a router with middleware
of its own under a prefix. The package brings:

| Middleware                                        | What it does                                             |
| ------------------------------------------------- | -------------------------------------------------------- |
| `sessions(SessionConfig { keys: [key] })`         | short texts by name in a signed cookie, `c.session`      |
| `cors(Cors { origins: ["https://app.example"] })` | lets other sites call this one from a browser            |
| `timeout(Duration::secs(10))`                     | 503 for what takes longer                                |
| `tracing()`                                       | a span and a duration for each request (feature `trace`) |

### A whole service

[`examples/notes`](examples/notes) keeps notes in PostgreSQL, with the
`postgres` and `trace` packages.

## Security

- Session cookies are signed with HMAC-SHA-256, checked in constant time
  before anything in them is read, and expire. They are `HttpOnly`,
  `SameSite=Lax`, `Secure` and named `__Host-..` unless
  `allow_plain_http` is set. They are not encrypted: the client can read
  what is in them, and an old one works until it expires.
- `c.json()` takes only a body that says it is JSON, which a form on
  another site cannot; `c.form()` relies on `SameSite`.
- Static files: `..`, hidden names, backslashes and symbolic links are
  404s, and the path is decoded once.
- `cors` refuses `*` together with credentials.
- Bodies are read up to `max_body` (1 MiB).
- A client's `x-request-id` and `traceparent` are ignored unless
  `trust_request_id` and `tracing(true)` say they come from a proxy of
  yours.
- `redirect` goes to paths of this site only.

## Limits

- A panic in a handler ends the program, as anywhere in Nabi: `throw`,
  do not index past the end.
- One range of a static file per request; asked for several, the whole
  file is sent. No compression of static files (`ServeOptions.http` has
  compression for answers), no HTTP/3, no templates.
- `Context::peer` is the other end of the connection. Behind a proxy that
  is the proxy, and only its header (`x-forwarded-for`) knows the client:
  trust it only when every request comes through your proxy.
- On wasm32-wasip2 it serves too, on one thread, but there are no signals
  to stop it with: use `App::server` and `shutdown`.

## Docs

https://docs.nabi-lang.org/packages/router/latest

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE), at
your option.
