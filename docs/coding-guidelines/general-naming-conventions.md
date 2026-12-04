# General naming conventions

Now, let's discuss how we approach naming conventions. As was mentioned in [Learning guidelines - Domain Driven Development](../learning-guidelines/basic-principles.md#domain-driven-development), all is based on common vocabulary that is shared among our programmers.


## Shared conventions between projects

The shared vocabulary is also shared between projects, as much as possible. User in one project, means the same thing in all other projects. 

Of course, every project has a unique set of words, but we try to share as many of these as possible, with other projects of similar type. 

## Singular vs Plural

We use singular and plural forms in natural form, for example, if we have a database provider working with users, the name of that provider would be _UsersProvider_, because it works with all users, and not just a single user.

The same goes for managers (_UsersManager_, _OrdersManager_), services (_PaymentsService_, _TokensService_) and for side-layer containers (_StringHelpers_, _StringExtensions_, _UserMappers_), which hold more than one helper, extension or mapper.

The exceptions follow natural language, too:

- **Uncountable nouns stay singular** — _AuthManager_, _SecurityProvider_, _MusicProvider_, _InventoryManager_. There is no "musics".
- **A single external system stays singular** — _EmailProvider_, _ActiveDirectoryProvider_.

## Same conventions through the system

Few more examples:

- REST endpoint would be _/api/users_
- Javascript provider calling that endpoint would be _usersProvider_
- Svelte component would be stored in folder _Users_ and it's name would be _Users.svelte_
- ASP.NET controller handling _/api/users_ endpoint would be called _UsersController_
- manager handling users would be called _UsersManager_
- provider handling users would be called _UsersProvider_
- database table would be called _\_user\_info\__, because _user_ is a keyword, but names of tables are in singular form
- database view joining users' data to complete view would be called _users_, names of views are in plural form
- database stored function to create a user would be called _create\_user_, to retrieve user would be called _get\_user_ and to retrieve all users would be called _get\_users_ 

As you can see in the example above, we keep the same naming convention for all the way through all layers of application, from client side, to database.

## Used verbs

This is a list of standard verbs we use to describe an action:

- Create
- Update
- Delete
- Get - get functions return object(s) as they are, in a complete set
- Fetch - fetch functions are a hand-written raw transport call to an outside system (third-party API, socket, …) and return what it sends; a Get wraps them for the rest of the code. Functions generated from database functions keep the database name in every layer (_get\_users_ → _getUsers_), never Fetch
- Load - load functions bring data in and keep it: they fill a target (a table, a store, a page) and are called for that effect, not for a return value
- Search - search functions return object(s) based on criteria and paging settings (page size, page number)
- Process - process functions are used for mass processing of data, for example, when you import data to a _stage_ table and then run a function that process them to final data stored in _public_ table
- Map - map functions are used for mapping objects from one type to another, generally speaking, for data transformations
- Check - check functions inspect current state and return a verdict, either a boolean or a small detail object. They are read-only — no mutation, no side effects. Examples: _CheckValidity_, _CheckOverflow_, _CheckPermission_, _CheckIfStale_

There are also some specific verbs we use to describe specific actions:

- Generate - generate functions generate data based on inputs
- Parse - parse functions parse input data, usually, CSV files, Excel sheets, text files, and others
- (Bulk)Copy - copy functions are special functions that, usually, copy data in big chunks to database with _COPY_ command
- Send - send methods are used for actions related to email, SMS or other notification service, for example, _SendEmail_, _SendNotification_, and so on

### Check vs Validate vs Verify vs Is/Has/Can

These four shapes are easy to confuse but each has its own job:

| Verb | Returns | Mutation? | Used for |
|------|---------|-----------|----------|
| _Is_/_Has_/_Can_/_Should_ + noun | boolean | No | Pure predicates that read like properties: _IsActive_, _HasPermission_, _CanEdit_, _ShouldRetry_ |
| _Check_ + noun | boolean or detail object | No | Inspect current state, return a verdict: _CheckValidity_, _CheckOverflow_ |
| _Validate_ + noun | throws / result / errors[] | No (or normalization only) | Gate input at a boundary, e.g. an I/O layer: _ValidateUserInput_, _ValidateOrder_ |
| _Verify_ + noun | throws / boolean | No | Assert a postcondition or check a claim made elsewhere: _VerifySignature_, _VerifyPanelLanded_ |
| _Ensure_ + noun | the thing | **Yes** — creates if missing | Idempotent upsert: _EnsureDirectory_, _EnsureRow_ |

When a UI library inspects DOM state and needs to report whether something is in the expected configuration, _Check_ is the right verb. When an I/O layer rejects malformed input, _Validate_ is the right verb. Don't use one where the other fits.

## Name structure

Names in our framework follow these simple rules:

- For object names: [noun in plural form] + [object type name], for example, _UsersController_, _UsersHelpers_, _UsersManager_, and so on
- For endpoints: [noun in plural form], for example, /api/users, /api/groups, and so on
- For data tables: [noun in singular form], for example, _user_, _user_group_, _user_group_member_, _user_setting_, and so on
- For object methods and stored functions in database: [verb]+[noun, usually in singular form], for example, _CreateUser_, _DeleteUser_, _CopyUsers_, _ParseUserGroupMembersCSV_

There are also rules that specify hierarchy of names:

- For example, _User group member_ is divided in to primary object, and secondary object. Primary is _User group_, secondary _Member_
- When you name a method that creates a secondary object, use both names, for example, _CreateUserGroupMember_, do not omit primary object, be specific
    - If you create a provider named _UserGroupsProvider_, you can name the method _CreateMember_, because the primary object is defined by the provider name
- Do not use abbreviations, for example, _CreateUGMember_, use full primary and secondary object names
- If you create a database view, primary object name is in singular, secondary in plural, for example, _user\_group\_members_
- If you create a database function, primary object name is in singular, secondary in plural, for example, _search\_user\_group\_members_

## Say what the value holds, not just its concept

A name must convey the **value** a variable holds, not merely the concept it relates to. The reader should never have to guess whether a name refers to codes, ids, or full codes — the name should already answer that.

- A `text[]` of permission full codes is `permission_full_codes`, not `perms`. `perms` names the *concept*; it doesn't say what shape of value is inside — a code? an id? a full code? an object?
- A user's identifier is `user_id`; the user row or object is `user`. Don't call an id `user`.
- A date on which something expires is `expiration_date`, not `expiration`.
- A `color` property is ambiguous — do you enter `"red"`, `"#ff0000"`, `"rgb(255,0,0)"`, or a palette id? Name it for the value it expects: `color_name`, `color_hex`, `color_rgb`, or `color_id`.

This is the same instinct as [Do not use abbreviations](#name-structure), taken one step further: an unabbreviated but vague name (`permissions` for an array of codes) is still ambiguous. Spell out *both* the concept and the kind of value. The extra characters cost nothing; the ambiguity they remove is paid back on every read.

## Language specific conventions

There are language/framework specific naming conventions for every language/framework we use. 

<div class="grid cards" markdown>

- [__C#/.NET__ ](../coding-guidelines-csharp/naming-conventions.md)
- [__Elixir__](../coding-guidelines-elixir/naming-conventions.md)
- [__PostgreSQL__](../coding-guidelines-postgres/naming-conventions.md)
- [__Svelte.dev__](../coding-guidelines-svelte/naming-conventions.md)
- [__JavaScript / web-components__](../coding-guidelines-javascript/naming-conventions.md)
- [__Python__](../coding-guidelines-python/naming-conventions.md)
- [__PowerShell__](../coding-guidelines-powershell/naming-conventions.md)

</div>