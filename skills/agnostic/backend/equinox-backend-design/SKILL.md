---
name: equinox-backend-design
description: |
  Place backend code in the Equinox Backend Design structure: client contract, domain packages
  with their layers and shared packages. Use when creating, moving or reviewing a file of a
  Spring backend built on Equinox, adding a domain or an endpoint, customizing its security or
  Spring configuration, or checking dependency direction between packages.
---

# Equinox Backend Design

Every file has one owner. Three leading words carry the model:

- **Contract**: what the backend and its clients share. Lives in the `core` module.
- **Domain**: one business area and all its layers. Lives in `services/<domain>/`.
- **Shared**: a mechanism that serves the whole backend. Lives in a package named by role.

## Structure

```
core/  (shared module)
├── Constants                    JSON keys, table and column names
├── enums/                       enums on the wire
├── helpers/                     <App>Endpoints, <App>InputsValidator
└── utils/                       pure functions both sides need

backend/src/main/
├── java/<base>/<app>/
│   ├── Launcher                 composition root
│   ├── configuration/           indexes, static resources, CORS, user locale
│   ├── security/                same folders as Equinox's environment.security
│   │   ├── authentication/      authentication token
│   │   ├── authorization/
│   │   │   ├── AuthorizationExpressions
│   │   │   ├── annotations/     @Is<Role> meta-annotations
│   │   │   └── policies/        <Entity>AccessPolicy
│   │   ├── configuration/       filter chain and filter beans
│   │   └── filters/             token filter
│   ├── validation/
│   │   ├── annotations/         constraint annotations
│   │   └── validators/          their validators
│   ├── events/                  application event, event types, emitter, collector contract
│   ├── constants/               server-only values, message keys
│   ├── helpers/                 stateful infrastructure beans
│   ├── utils/                   server-only pure functions
│   └── services/
│       ├── <single-domain>/     one element per layer
│       │   ├── controller/
│       │   ├── service/
│       │   ├── repository/
│       │   ├── entity/
│       │   └── dtos/
│       ├── <multi-domain>/      several elements per layer
│       │   ├── controllers/
│       │   │   └── <sub>/
│       │   ├── services/
│       │   │   └── <sub>/
│       │   ├── repositories/
│       │   │   └── <sub>/
│       │   ├── entities/
│       │   │   └── <sub>/
│       │   ├── dtos/            DTOs used by both directions or nested
│       │   │   ├── requests/
│       │   │   ├── responses/
│       │   │   └── converters/  every entity-to-DTO mapping
│       │   └── queries/         batch synchronization only
│       │       ├── batch/       BatchQuery implementations
│       │       ├── items/       batch items
│       │       └── procedures/  synchronization procedures
│       ├── scope/               operations a given user can perform on an entity
│       └── notifications/       application event consumers
└── resources/
    ├── app.properties
    ├── equinox.config           server secret, resource folders, default profile picture
    └── lang/custom_messages.properties
```

A domain holds only the layers it uses. A sub-domain is a folder of the same name inside each
layer it needs (`controllers/<sub>/`, `services/<sub>/`, `repositories/<sub>/`,
`entities/<sub>/`), not a new domain.

## Layer folder names

Name each layer folder by what it holds, counting its sub-domain folders: one element →
singular (`controller/`, `service/`, `repository/`, `entity/`), two or more → plural
(`controllers/`, `services/`, `repositories/`, `entities/`). Decide per layer, not per domain.
`dtos/`, `queries/` and their subfolders are always plural. When a second element arrives,
rename the folder in the same change. The plural names below stand for either form.

## Placement

Ask in order. The first match wins.

1. A client needs it too (key, endpoint path, input limit, wire enum) → **contract**.
2. It belongs to one business area → that **domain**, in the layer of its kind.
3. It serves several domains → the **shared** package of its role.

Three kinds skip question 2, whichever domain owns their entity: a scope provider goes in
`services/scope/`, an access policy and its annotations go in `security/authorization/`, an
indexes creator goes in `configuration/`.

## DTO conversion

Every entity-to-DTO mapping lives in `dtos/converters/<Entity>DtoConverters`: a class with a
private constructor and static methods, one per DTO, single item or list. The entity stays
`DTOConvertible` and its `convertToRelatedDTO` delegates to that class. List methods use
`DtoUtil`. Services call the converter and build no response DTO from an entity themselves.

## Security and configuration

Equinox ships working defaults: `SecurityConfig` (stateless chain and token filter),
`MessageSourceConfig` and `EquinoxLocaleConfig`. Add a class only where the backend departs from
them, and report an app copy of a default as a broken rule.

| Need | File |
| --- | --- |
| Change public paths, chain settings or the access denied response | `security/configuration/`: `SecurityConfig` subclass overriding the matching protected method |
| Own every chain rule | `security/configuration/`: `SecurityFilterChain` bean that declares all public paths and adds the token filter |
| Grant authorities or skip token processing | `security/filters/`: `EquinoxTokenAuthenticationFilter` subclass, declared in `security/configuration/` with a disabled `FilterRegistrationBean` |
| Carry extra authentication state | `security/authentication/`: `EquinoxUserAuthentication` subclass |
| Allow only the requested user | Equinox `@IsAuthorizedUser` on the endpoint, no new file |
| Allow only a role on an entity | `security/authorization/`: `@Is<Role>` annotation and `<Entity>AccessPolicy` |
| Create table indexes | `configuration/`: `IndexesCreator` subclass, a `@Component` whose `createIndexes` runs on `@PostConstruct` |
| Serve static resources or set CORS | `configuration/`: one `@Configuration` class each |
| Change how the user locale is resolved | `configuration/`: `EquinoxUserLocaleResolver` and `EquinoxEnvironmentService` subclasses, registered in `Launcher` with `initialize` before the first `getInstance()` |
| Set server secret storage, resource folders or the default profile picture | `resources/equinox.config`, no class |
| Add or translate messages | `resources/lang/custom_messages*.properties`, no class |

Prefer the `SecurityConfig` subclass: a custom chain inherits none of the Equinox rules. When an
explicit `@ComponentScan` covers Equinox's `environment.security`, add
`AutoConfigurationExcludeFilter` to it, so the defaults load after the app's beans and yield to them.

Before writing one of these classes, read its page in `N7ghtm4r3/Equinox`, at the tag
`equinox-backend/<version>` the backend depends on: `docs/backend/Configurations.md`,
`docs/backend/Security/`, or `docs/backend/APIs/` for indexes and locale.

## Equinox building blocks

| File | Layer | Built on |
| --- | --- | --- |
| Controller | `controllers/` | `DefaultEquinoxController`, `@RequestPath` per route |
| Users controller, service, repository, entity | `services/users/` | `EquinoxUsersController`, `EquinoxUsersService`, `EquinoxUsersRepository`, `EquinoxUser` |
| Membership entity, service, repository | domain, sub-domain | `EntityMember`, `MembersService`, `MembersRepository` |
| Scope provider | `services/scope/` | `Scoped`, `@ScopeProvider` |
| Entity | `entities/` | `EquinoxItem`, `@EmptyConstructor`, `DTOConvertible` for its response |
| Request and response DTO | `dtos/` | `@DtoRequest`, `@DtoResponse`, `@DTO` |
| Converter | `dtos/converters/` | `DtoUtil.convertToDTOs` |
| Batch synchronization | `queries/` | `@BatchQueryImpl`, `@BatchQueryItem`, `@BatchSyncProcedureImpl` |
| Event emitter and consumer | `events/`, consumer domain | `@EventsNotifier`, `@EventsHandler`, `@EventConsumer` |
| Validator | `validation/validators/` | `@ConstraintValidatorDefinition` |

## Dependency direction

```
controllers → services → repositories → entities → dtos
                  ↓
               queries
```

| Package | Imports | Never imports |
| --- | --- | --- |
| `controllers/` | own services, DTOs, authorization annotations, the authenticated user entity | repositories, queries |
| `services/` | own layers, other domains' services and entities, shared packages | controllers, other domains' repositories |
| `repositories/` | entities, contract | services, controllers |
| `entities/` | other entities, DTOs and converters for their conversion, contract | repositories, services |
| `dtos/` | other DTOs, validation annotations, contract | entities (`converters/` excepted) |
| `dtos/converters/` | entities, DTOs, contract | repositories, services, controllers |
| `queries/` | own items, contract | services, controllers |
| `services/scope/` | services and entities of the domains it connects | controllers, repositories |
| `configuration/` | shared packages, users entity, contract | controllers, services, repositories |
| `security/authentication/`, `security/filters/` | each other, users entity and repository | controllers, services |
| `security/authorization/policies/` | repositories, entities | controllers |
| `security/configuration/` | the other `security/` packages, users repository, contract | controllers, services |

Equinox generic base types may require a controller to name its repository as a type argument.
That declaration is allowed; calling the repository from the controller is not.

## Workflow

1. List the files the request creates, moves or reviews.
2. For each file, record its project imports and the domains that use it.
3. Place it with the Placement questions, name its layer folder by the naming rule, and check
   imports against the direction table.
4. Complete in the requested mode.
   - **Review**: report layer, current path, target path and each broken rule. Change no file.
   - **Implement**: move only what was asked, with the VCS move command. Update package
     declarations and imports, check component, entity and repository scan roots, then build the
     backend and every module that depends on `core`.

## Completion

- Review: every file has an owner and a target path, and each broken rule cites its import.
- Implement: every file sits in its folder, no import points at an old path, the build passes.
- Both: every `@Is<Role>` expression names an existing policy bean and method. The compiler does
  not check that string.
