## 29th April 2020 ([recording link](https://www.youtube.com/watch?v=uRhgnab-uH4))

*   **Moderator**: Marion
*   **Note Taker**: Vishwa
*   **Demos:** Tanmai, Rishi, KP, Tiru, Aleksandra, Gavin, Sean

### Hasura Con'20 announcement ([recording](https://www.youtube.com/watch?v=uRhgnab-uH4))

* Hasura will host its first user conference from 3rd to 10th of June
* Check out workshops and confirmed speakers on the [event website](https://hasura.io/events/hasura-con-2020/)
* We're looking for speakers. Submit a talk [here](https://docs.google.com/forms/d/e/1FAIpQLScW8-f8XBStaODlg_FgieTmtuv2XyqrvKYRBT7hzdmjHpVerw/viewform)

### `v1.2` release party ([recording](https://www.youtube.com/watch?v=uRhgnab-uH4&t=240s))

* `v1.2` is out 🎉
* Growth of contributors & Hasura team as one big family across many time zones
* One of the most popular features of this release is **actions**: integrating custom business logic easily with REST APIs
* A `v1.2` refactor will allow us to add new features faster

### Actions update ([recording](https://www.youtube.com/watch?v=uRhgnab-uH4&t=708s))

* [Actions](https://hasura.io/docs/1.0/graphql/manual/actions/index.html) now have query support: support for custom queries in actions
* Actions now allow Postgres scalars like timestamptz, geography, JSONB
* Improved debugging for actions: get metadata about error response
* Action relationships: connecting actions to rest of the graph through relationships

### Migrations workflow v2 ([recording](https://www.youtube.com/watch?v=uRhgnab-uH4&t=1390s))

* [A new workflow](https://hasura.io/docs/1.0/graphql/manual/migrations/index.html) has been introduced for Hasura migrations
* Schema migrations are now isolated from metadata
* There are no more YAML files, but SQL files
* SQL files are incrementally added
* Files are easier to review due to improved metadata tree
* Performance improvement for schema migrations: time for 1k migrations improved from 30 minutes to 16 seconds

### Permissions & data validations ([recording](https://www.youtube.com/watch?v=uRhgnab-uH4&t=2024s))

* Improved permissions: Check values with post-update check after the update mutation
* We have a [new data validations page in docs](https://hasura.io/docs/1.0/graphql/manual/schema/data-validations.html)
* Common data validation methods as of `v1.2`:
	* [Postgres check constraints](https://hasura.io/docs/1.0/graphql/manual/schema/data-validations.html#using-postgres-check-constraints)
	* [Postgres triggers](https://hasura.io/docs/1.0/graphql/manual/schema/data-validations.html#using-postgres-triggers)
	* [Hasura permissions](https://hasura.io/docs/1.0/graphql/manual/schema/data-validations.html#using-hasura-permissions)
	* [Hasura actions](https://hasura.io/docs/1.0/graphql/manual/schema/data-validations.html#using-hasura-actions)

### CMS style features in the Hasura console ([recording](https://www.youtube.com/watch?v=uRhgnab-uH4&t=3151s))

* Bulk delete rows
* Persisting table state
* Accept query params for filters and order by
* Selector component for enum fields
* Selector components for foreign key relations
* [GitHub issue with future console style features](https://github.com/hasura/graphql-engine/issues/4609)

### Relay support ([recording](https://www.youtube.com/watch?v=uRhgnab-uH4&t=3462s))

* Implementation challenge: using fragments, client-side magic of Relay
* Hasura & Relay: Hasura has powerful GraphQL queries making it hard to generate SQL queries from Relay
* Cosmetic additions: e.g. camelCase support
* We'll add Relay support with `v1.3`

### Community contributions: actions codegen ([recording](https://www.youtube.com/watch?v=uRhgnab-uH4&t=3907s))

* You can build your own codegen for action handlers to get a boilerplate REST handler for the framework of choice
* Demo: GraphQL schema to Java type generator in a template
* [GitHub repo with existing codegens](https://github.com/hasura/codegen-assets)
* We're looking for contributions on codegens! [Refer to the GitHub issue](https://github.com/hasura/graphql-engine/issues/4578)

### Community demo: AuthGuardian with Hasura by Sean Grove ([recording](https://www.youtube.com/watch?v=uRhgnab-uH4&t=4556s))

* [AuthGuardian](https://www.onegraph.com/docs/auth_guardian.html) has specific support for Hasura
* You can implement social media login with AuthGuardian
* There is a structured editor for setting default roles and declaring rules
* AuthGuardian can identify where to place the role in the JWT

Thank you so much for joining - see you next time! 👋





