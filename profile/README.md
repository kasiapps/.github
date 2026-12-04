<p align="center">
  <a href="https://kasiapp.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
      <img src="assets/hero-light.svg" width="100%" alt="Kasi. Velocity, compiled. A PHP 8.5 framework: everything reflective happens at build time, and production runs static, typed PHP.">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://kasiapp.com"><b>kasiapp.com</b></a>
  &nbsp;&middot;&nbsp;
  <a href="https://packager.kasiapp.com"><b>Kasi Packager</b></a>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/stack-dark.svg">
    <img src="assets/stack-light.svg" width="100%" alt="The stack: PHP 8.5, FrankenPHP, Inertia 3, Vue, shadcn-vue, Tailwind 4, Bun, Pest, PHPStan max.">
  </picture>
</p>

With Kasi you declare routes, commands, MCP tools, validation rules and access checks as attributes on your own classes. `kasi build` reads them once and writes plain, typed PHP, so production boots without reflecting on anything. Every route, Data shape and rule has been checked before the first request arrives. If you know Laravel, Tempest, or Symfony, you already know Kasi. The conveniences are familiar; the glue a framework usually works out on every request is written once, by the build.

## One Data object per use case

A use case is one immutable `Data` class. It is the request, the working state and the response.

```php
final class CreateInvoice extends Data
{
    /** @param list<LineItem> $lines */
    public function __construct(
        #[Required, Uuid]   public readonly string $customerId,
        #[Required, Min(1)] public readonly array $lines,
        #[State] public readonly ?Money $total = null,
    ) {}
}
```

An Action takes it in and hands it back. Its attributes are the only wiring it needs:

```php
#[Post('/invoices'), Command('invoice:create'), McpTool('create_invoice')]
#[Can(InvoiceAbility::Create)]
final readonly class CreateInvoiceAction
{
    public function __construct(private Flows $flows) {}

    public function __invoke(CreateInvoice $data): CreateInvoice
    {
        return $this->flows->for($data)
            ->through(LoadCustomer::class, Price::class, Persist::class)
            ->run();
    }
}
```

- **Validated once.** The rules come from the attributes and compile to code. `#[State]` fields are never read from input.
- **Authorized on every transport.** `#[Can]` runs before the Action, whether the call came over HTTP, the console or MCP.
- **Typed through the Flow.** The Flow is a `Flow<CreateInvoice>`, so a stage typed for another Data class fails static analysis.
- **Rendered by a Responder.** The result becomes JSON, an Inertia page, a console table or an MCP result. The Action never knows which.

<details>
<summary><b>What a stage looks like</b></summary>
<br>

```php
/** @implements Stage<CreateInvoice> */
final class Price implements Stage
{
    public function __invoke(Data $data, Closure $next): Data
    {
        $total = array_sum(array_map(fn (LineItem $l) => $l->amount, $data->lines));

        return $next($data->with(total: new Money($total)));
    }
}
```

A stage never changes the Data in place. It passes a new copy on with `$next($data->with(...))`. `$data->fail(...)` stops the Flow early, and the Responder switches on the Data's status. A stage that hands back another Data class fails at the next stage boundary with a `FlowException`, and a stage that finds a field an earlier stage should have filled still empty throws `FlowException::missing`, so nothing passes silently.

</details>

## One Action, every transport

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/transports-dark.svg">
    <img src="assets/transports-light.svg" width="100%" alt="One CreateInvoiceAction. Post, Command and McpTool build the same CreateInvoice Data. #[Can] runs first, a Flow passes it through LoadCustomer, Price and Persist, and a Responder writes JSON or an Inertia page, a console table or JSON, or an MCP tool result. Adding #[Async(status: true)] queues the Action on every transport instead: a 202, a job id or the queued job, and an operation the caller polls.">
  </picture>
</p>

```bash
# POST /invoices from a signed-in page: CSRF and #[Can] apply
php kasi invoice:create --input=@invoice.json --as=<user-id> --json
php kasi mcp:serve    # serves create_invoice to agents
```

- Add `#[Async(status: true)]` (the Data implements `Message`) and every transport queues the Action instead: the route answers 202, the command prints the job id, the MCP tool returns the queued job, and the caller polls the operation.
- A validation failure means the same thing everywhere: a 422 for a JSON client (an Inertia form goes back with its errors), exit code 1 on the console, an error result over MCP.
- MCP is a transport like HTTP. `#[McpTool]` turns an Action into a tool whose schema comes from its Data, served over stdio and Streamable HTTP with bearer tokens and the same `#[Can]` checks.
- In development, a separate MCP server gives coding agents the app's routes, Data and docs, and `kasi test` reports its results to them as one JSON object.

## Reflect once, run static

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/build-dark.svg">
    <img src="assets/build-light.svg" width="100%" alt="kasi build reads your attributes, Data classes, modules, typed config, models and pages once and writes var/build: routes, actions, the container, the compiled Data units that hydrate and validate, MCP tools, a manifest and TypeScript types. Staging and production boot only from those files, with no reflection, attribute parsing or file scanning; a stale build throws a BootException.">
  </picture>
</p>

`kasi build` writes `var/build/`: the routes, the Action entries, the container graph, the compiled Data units that hydrate and validate, the MCP tools and a build manifest, plus TypeScript types for the frontend and, for staging and production, an opcache preload list. Staging and production boot only from those files. In development, boot notices changed sources and rebuilds in a child process, so you never run `kasi build` while you work.

That leaves the runtime as static PHP, in the framework and in your app. There is no `__get`, `__set`, `__call` or `__callStatic`, no dynamic properties, no runtime reflection, no `eval`, no `$$variables` and no `extract` or `compact`. The framework passes PHPStan at level max with every rule on, tests included, with no baseline and no ignores. Its `kasi.*` rules ship with it and run on your app too. Classes are final and readonly by default, with `strict_types` everywhere. The container is compiled with singleton, scoped and transient lifetimes, and captive dependencies are caught at build time.

Because nothing is guessed at runtime, the app is safe in long-running workers. `php kasi serve` starts a pinned FrankenPHP in worker mode: the app boots once and serves many requests, and request state is scoped and reset between units of work. The app, its build and the server can ship as one static binary.

## The convenience stays

In a runtime framework, packages are discovered and config is read again on every boot. That discovery exists because standalone packages have to work beside neighbors they have never met. Kasi is one package, `kasi/framework`, so the build sees every module, Data class, model and table, and writes the glue ahead of time. That is the work of an old instrument, the compiler.

| The runtime way | The Kasi way |
| --- | --- |
| `'unique:users,email'`, a SQL error at runtime | `#[Unique(User::class)]`, with the table and column checked by the build |
| A workflow name repeated in `start()`, in signals and in tests | `start(FulfilOrder::class, ...)`: the name comes from the class |
| A queue connection as a driver string plus an options bag | `new RedisConnection(blockFor: 10)`, with constructor literals that are type-checked |
| Packages discovered and config read on every boot | Modules compiled into one container graph, config typed and checked against its schema |

`route()`, `config()` and `app()` are still there, typed and compile-safe.

## Typed from PHP attribute to Vue prop

The frontend is Inertia 3, Vue, shadcn-vue and Tailwind 4, built with Bun.

```vue
<script setup lang="ts">
import { Link, router } from '@inertiajs/vue3'
import { invoices } from '@/kasi/routes'
import type { InvoicesShowProps } from '@/types/pages'

const props = defineProps<InvoicesShowProps>()

function destroy() {
  router.delete(invoices.destroy(props.invoice))
}
</script>

<template>
  <Link :href="invoices.edit(props.invoice)">Edit</Link>
</template>
```

- Every Data class becomes an ES-module TypeScript type on `kasi build`.
- Every named route gets a typed helper that builds the URL exactly as the server does.
- Client-side validation uses the same rules as the server.
- Rename a route or a field, rebuild, and every stale call stops type-checking.

## 53 areas, one package

`kasi/framework` is a single Composer package with one version and one `Kasi\` namespace.

| Group | Areas |
| --- | --- |
| **Core** | `Kernel` `Data` `Api` `Inertia` `Db` `Cli` `Components` `Html` |
| **Auth** | `Jwt` `Oidc` `Passkeys` `OAuthServer` `Privacy` |
| **Messaging** | `Queue` `QueueRedis` `Broker` `BrokerAmqp` `Durable` `Broadcast` |
| **Delivery** | `Mail` `Mailbox` `Notifications` `Webhooks` |
| **APIs** | `Mcp` `GraphQL` `Grpc` `Rpc` `Xml` `Psr` `HttpCache` |
| **Product** | `Billing` `BillingStripe` `Search` `Ai` `Tenancy` `Import` |
| **Platform** | `I18n` `Features` `HttpClient` `Process` `Storage` `Redis` |
| **Observability** | `Otel` `Sentry` `Monolog` `Metrics` `Pulse` |
| **Dev only** | `Testing` `Dev` `Profiler` `Repl` `PHPStan` `Rector` |

`kasi release` leaves the dev-only areas and the dev tools out of what ships. CSRF protection, sealed cookies, CSP nonces and rate limits are on by default. Pest is built in, with a booted app per test, a fake for every port and one fixture that works on every transport.

## Get started

You need PHP 8.5, Composer 2 and [Bun](https://bun.sh). Kasi packages are served by Kasi Packager rather than Packagist. Set Composer up once per machine with a token from the [Tokens page](https://packager.kasiapp.com/composer-tokens):

```bash
composer config --global http-basic.packager.kasiapp.com <email> <token>
composer config --global repositories.kasi composer https://packager.kasiapp.com
```

Then create the app:

```bash
composer create-project kasi/kasi my-app
cd my-app
bun install
composer dev
```

`composer dev` runs Vite and a queue worker. In a second terminal, `php kasi dev --serve` serves the app at `http://127.0.0.1:8000`. An app holds only your code: Data classes, Actions, stages, pages and your domain. A config file appears only when you change a default.

The guide and the versioned documentation are at [kasiapp.com](https://kasiapp.com).

<br>

<p align="center">
  <a href="https://kasiapp.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/footer-dark.svg">
      <img src="assets/footer-light.svg" width="100%" alt="The instrument is back. Kasi, velocity compiled.">
    </picture>
  </a>
</p>

<p align="center">
  <a href="https://kasiapp.com"><b>kasiapp.com</b></a>
  &nbsp;&middot;&nbsp;
  <a href="https://packager.kasiapp.com"><b>Kasi Packager</b></a>
</p>
