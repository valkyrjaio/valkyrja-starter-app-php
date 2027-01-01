<p align="center"><a href="https://valkyrja.io" target="_blank">
    <img src="https://raw.githubusercontent.com/valkyrjaio/art/refs/heads/26.x/long-banner/orange/php.png" width="100%">
</a></p>

# Valkyrja Starter (App)

Starter template for building PHP applications on the
[Valkyrja][Valkyrja url] framework.

This repository gives you a working Valkyrja application as a starting point —
HTTP and CLI kernels pre-wired, example controllers and commands, configuration
scaffolding, and a ready-to-customize `App/` namespace. The starter passes the
same linting, static analysis, and architectural rules as the Valkyrja
framework itself, so you can focus on building your application rather than
cleaning up the foundation.

<p>
    <a href="https://packagist.org/packages/valkyrja/application"><img src="https://poser.pugx.org/valkyrja/application/v" alt="Latest Stable Version"></a>
    <a href="https://packagist.org/packages/valkyrja/application"><img src="https://poser.pugx.org/valkyrja/application/require/php" alt="PHP Version Require"></a>
    <a href="https://packagist.org/packages/valkyrja/application"><img src="https://poser.pugx.org/valkyrja/application/license" alt="License"></a>
    <a href="https://github.com/valkyrjaio/valkyrja-starter-app-php/actions/workflows/ci.yml?query=branch%3A26.x"><img src="https://github.com/valkyrjaio/valkyrja-starter-app-php/actions/workflows/ci.yml/badge.svg?branch=26.x" alt="CI Status"></a>
    <a href="https://scrutinizer-ci.com/g/valkyrjaio/valkyrja-starter-app-php/?branch=26.x"><img src="https://scrutinizer-ci.com/g/valkyrjaio/valkyrja-starter-app-php/badges/quality-score.png?b=26.x" alt="Scrutinizer"></a>
    <a href="https://shepherd.dev/github/valkyrjaio/valkyrja-starter-app-php"><img src="https://shepherd.dev/github/valkyrjaio/valkyrja-starter-app-php/coverage.svg" alt="Psalm Shepherd"></a>
    <a href="https://sonarcloud.io/summary/new_code?id=valkyrjaio_application"><img src="https://sonarcloud.io/api/project_badges/measure?project=valkyrjaio_application&metric=sqale_rating" alt="Maintainability Rating" /></a>
</p>

What's in the Box
-----------------

- **Pre-wired HTTP and CLI kernels** — the application boots and responds to
  both web requests and command-line invocations out of the box
- **Example controllers and commands** — working code showing typical routing,
  request handling, and command dispatch patterns
- **Configuration scaffolding** — a `Config` class and a `Data/` directory for
  each protocol, with example files
- **Testing setup** — PHPUnit configured with example tests and the same
  structure used across Valkyrja's own components
- **Full CI pipeline** — PHPStan, Psalm, PHPCodeSniffer, PHP CS Fixer,
  PHPArkitect, and Rector all configured and passing on a clean clone
- **Worker runtime integrations** _(optional)_ — OpenSwoole, FrankenPHP, or
  RoadRunner for persistent-worker deployments

Installation
------------

### Use this template _(recommended)_

This repository is a GitHub template. Click the **Use this template** button
at the top of the repo to create a new repository in your own account,
pre-populated with the starter code. Clone the new repository, then install the
dependencies in it:

```
composer install
```

### Via Composer

```
composer create-project valkyrja/application your-project
cd your-project
```

### Clone manually _(for contributing to the starter itself)_

```
git clone git@github.com:valkyrjaio/valkyrja-starter-app-php.git
cd valkyrja-starter-app-php
composer install
```

Getting Started
---------------

### Project Structure

The key directories you'll work in:

```
app/
├── src/
│   └── App/           # your application code lives here
│       ├── Cli/       # CLI commands, providers, and configuration
│       ├── Grpc/      # gRPC services, providers, and configuration
│       ├── Http/      # HTTP controllers, providers, and configuration
│       └── Queue/     # queue jobs, providers, and configuration
├── bin/               # entry points for the command line and the workers
├── public/            # entry points for the web server
├── resources/         # view templates and assets
├── storage/           # logs and generated files
└── tests/             # your test suite
```

Your application code goes in the `App\` namespace under `app/src/App/`. The
starter provides example HTTP controllers and CLI commands you can study,
modify, or replace.

### Running Your Application

**HTTP (built-in PHP server):**

```
php -S localhost:8080 -t app/public
```

Navigate to `http://localhost:8080` to see the home page. To list the example
routes, run `php app/bin/cli http:list`, a command that the framework provides.

**CLI:**

```
php app/bin/cli
```

Run with no arguments to see the list of available commands.

**gRPC:**

```
php app/bin/grpc '/app.Greeter/SayHello=world'
```

gRPC mandates HTTP/2 with trailers, so the framework ships no in-core server and
this entry opens no port. It bootstraps the application once, then dispatches
each `/package.Service/Method=message` argument exactly as a transport adapter
would, and writes the status and any response messages to stdout. Pass several
arguments to dispatch several calls. To serve real traffic, supply a transport
adapter and hand it the service handler.

**Queue:**

The module ships three entry classes — `App`, `InternalApp` and `PushApp` — for
the three ways a job reaches an application. The files below drive them.

```
php app/bin/queue
```

A worker that takes jobs from Redis. It reads `QUEUE_REDIS_HOST`,
`QUEUE_REDIS_PORT`, `QUEUE_REDIS_PREFIX`, `QUEUE_NAME` and `QUEUE_WORKER_NAME`
for the connection and this worker's own slot, and `QUEUE_MAX_JOBS` and
`QUEUE_MAX_SECONDS` for a bounded lifetime. A zero on either bound means no
bound. The framework ships the entry and not the server, so a process manager
keeps the worker alive.

Warning: give each worker its own `QUEUE_WORKER_NAME`, such as a pod ordinal or
a supervisor slot number. Two workers that share a name share an in-flight list,
and then a restart of one hands the other's running job back as a second
delivery.

```
php app/bin/queue-internal <sync|deferred|inmemory> [ack|retry]
```

The three in-process clients, which need no broker at all. A sync push runs the
job and blocks, a deferred push buffers until the response is out, and an
in-memory push holds the job until something drains it.

```
php app/bin/queue-sync 42
```

One job through the sync client, which is the smallest shape that runs a job.

A hosted processor that pushes jobs over HTTP reaches `app/public/queue.php`
instead. The front controller settles each job with a status code: 204 deletes
the message, 503 asks for redelivery, and 422 ends the chain.

### Writing Code

**Adding a route:** see the example controller in `app/src/App/Http/Controller/`
and the route definitions it registers. For the full routing API, see the
[Valkyrja HTTP documentation][http docs url].

**Adding a command:** see the example command in `app/src/App/Cli/Command/`.
For the full CLI API, see the
[Valkyrja CLI documentation][cli docs url].

**Adding a gRPC service:** see the example service in
`app/src/App/Grpc/Controller/`. For the full gRPC API, see the component's
`README.md` in the framework.

**Binding services:** the dependency injection container is configured in the
`Provider` classes under each `App/` subdirectory. See the
[Valkyrja container documentation][container docs url] for the full API.

### Running Tests

Each tool has its own dependencies. Install those of PHPUnit one time:

```
composer install --working-dir=.github/ci/phpunit
```

Then run the tests:

```
composer phpunit
```

For coverage:

```
composer phpunit-coverage
```

### Running CI Checks Locally

The starter ships with the same CI pipeline as the Valkyrja framework. Run
any check via its composer script. Install the dependencies of a tool one time
before you run it, for example those of PHPStan:

```
composer install --working-dir=.github/ci/phpstan
```

```
composer phpstan
composer psalm
composer phpcodesniffer
composer phpcsfixer
composer phparkitect
composer rector
```

Deployment
----------

The starter runs on any PHP 8.4.27+ environment. For production, Valkyrja
supports several persistent-worker runtimes for significantly better
performance than traditional PHP-FPM:

- [**OpenSwoole**][openswoole url] — persistent worker via the OpenSwoole
  extension, in `app/bin/openswoole`
- [**FrankenPHP**][frankenphp url] — persistent worker via the FrankenPHP
  embedded runtime, in `app/bin/franken-worker.php`
- [**RoadRunner**][roadrunner url] — persistent worker via the Go-based
  RoadRunner manager, in `app/bin/roadrunner-worker.php`

See the [application documentation][application docs url] for the setup of each
runtime.
For containerized deployment, [`valkyrja-docker-php`][docker url] provides
ready-made Docker configurations.

Documentation
-------------

Full Valkyrja documentation lives in the [framework repository][docs url] and is
baked into the source tree so you can browse it offline. Read the Valkyrja
documentation online at [valkyrja.io/docs][docs site url].

For starter-specific questions, open an issue on this repository. For
framework questions, open an issue on the
[Valkyrja framework repository][framework url].

Contributing
------------

Contributions to the starter itself — improvements to the example code,
bug fixes, CI improvements — are welcome. See
[`CONTRIBUTING.md`][contributing url] for the submission process and
[`VOCABULARY.md`][vocabulary url] for the terminology used across Valkyrja.

License
-------

The Valkyrja framework and this starter are open-source software licensed
under the [MIT license][MIT license url]. See [`LICENSE.md`](./LICENSE.md).

[Valkyrja url]: https://valkyrja.io
[framework url]: https://github.com/valkyrjaio/valkyrja-php
[docker url]: https://github.com/valkyrjaio/valkyrja-docker-php
[openswoole url]: https://openswoole.com
[frankenphp url]: https://frankenphp.dev
[roadrunner url]: https://roadrunner.dev
[docs url]: https://github.com/valkyrjaio/valkyrja-php/tree/26.x/src/Valkyrja/README.md
[docs site url]: https://valkyrja.io/docs/
[application docs url]: https://github.com/valkyrjaio/valkyrja-php/tree/26.x/src/Valkyrja/Application/README.md
[http docs url]: https://github.com/valkyrjaio/valkyrja-php/tree/26.x/src/Valkyrja/Http/README.md
[cli docs url]: https://github.com/valkyrjaio/valkyrja-php/tree/26.x/src/Valkyrja/Cli/README.md
[container docs url]: https://github.com/valkyrjaio/valkyrja-php/tree/26.x/src/Valkyrja/Container/README.md
[contributing url]: https://github.com/valkyrjaio/.github/blob/26.x/CONTRIBUTING.md
[vocabulary url]: https://github.com/valkyrjaio/.github/blob/26.x/VOCABULARY.md
[MIT license url]: https://opensource.org/licenses/MIT
