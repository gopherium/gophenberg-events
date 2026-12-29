# Events

A plugin for [Gophenberg](https://github.com/gopherium/gophenberg), a
CMS written in Go. Visitors reserve seats for an event, and the site
keeps the reservations in a table of its own, on PostgreSQL and on
SQLite.

It has no page and no form. A reservation is a JSON request. The
plugin takes any event name, sets no limit on the seats of an event,
and does not store who reserved.

It is a small plugin on purpose, so you can also read it to learn how
to write yours. The code is in `events.go`, and the one table is in
`migrations/shared`.

> **Not for a public site yet.** Anyone can reserve seats with no
> sign-in, and nothing limits how often.

## Try it

The plugin needs a Gophenberg newer than v0.21.0, such as its `main`
branch. Version 0.21.0 never creates the plugin's table, so each
request answers 500.

No release of Gophenberg can install a plugin yet, so its `main`
branch holds a copy of this one for development. You need Go and
Docker. Do step 1 of
[local development](https://docs.gophenberg.org/start/local-development/),
then start a site with the plugin in the same folder:

```sh
make serve-examples
```

[Try the example](https://github.com/gopherium/gophenberg/blob/main/docs/src/content/docs/extending/plugin-tables.md#try-the-example)
says what you see then.

## What it answers

Reserve 3 seats, then read how many seats are reserved for the event:

```sh
curl -i -X POST http://localhost:8081/api/plugins/events/reservations -H 'Content-Type: application/json' -d '{"event":"gophercon","seats":3}'
curl 'http://localhost:8081/api/plugins/events/reservations?event=gophercon'
```

The first answers 201, and the second
`{"event":"gophercon","seats":3}`. The name of an event has 1 to 64
lowercase letters, digits or hyphens.

## Its setting

| Setting | Variable | Default | Values |
| --- | --- | --- | --- |
| Seats per reservation | `GOPHENBERG_PLUGIN_EVENTS__MAX_SEATS` | 4 | 1 to 50 |

A reservation of more seats answers 400. An administrator can also
change the setting on the **Plugins** screen, while the variable is
not set.

## Work on it

You need Go, in the version `go.mod` names or a newer one. The tests
need no database and no site:

```sh
go test ./...
```

They also check the plugin against the
[rules every plugin follows](https://github.com/gopherium/gophenberg/blob/main/docs/src/content/docs/extending/test-a-plugin.md).

## License

[Apache-2.0](LICENSE)
