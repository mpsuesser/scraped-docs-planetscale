---
url: https://planetscale.com/docs/api/reference/delete_keyspace
title: "Delete_keyspace"
description: ""
access_date: 2026-12-21T06:58:23.845Z
current_date: 2026-12-21T06:58:23.845Z
---

DELETE

/

organizations

/

{organization}

/

databases

/

{database}

/

branches

/

{branch}

/

keyspaces

/

{keyspace}

#### Authorizations

Authorization

string

header

required

The access token received from the authorization server in the OAuth 2.0 flow.

#### Scopes

branch:delete\_branch\_keyspace

oauth2

Delete keyspaces and cancel keyspace deletion requests on this branch

database:delete\_branch\_keyspaces

oauth2

Delete keyspaces and cancel keyspace deletion requests on development branches in a database

database:delete\_production\_branch\_keyspaces

oauth2

Delete keyspaces and cancel keyspace deletion requests on production branches in a database

organization:delete\_branch\_keyspaces

oauth2

Delete keyspaces and cancel keyspace deletion requests on development branches in an organization

organization:delete\_production\_branch\_keyspaces

oauth2

Delete keyspaces and cancel keyspace deletion requests on production branches in an organization

delete\_branch

service\_token

delete\_production\_branch

service\_token

#### Path Parameters

organization

string

required

Organization name slug from `list_organizations`. Example: `acme`.

database

string

required

Database name slug from `list_databases`. Example: `app-db`.

branch

string

required

Branch name from `list_branches`. Example: `main`.

keyspace

string

required

The name of the keyspace

#### Response

Returns a pending keyspace deletion request

id

string

required

The ID of the approval request

action

enum<string>

required

The action that needs approval

Available options:

`disable_multi_admin_deletion`,

`delete_keyspace`,

`delete_database`

expires\_at

string

required

When the request expires

approved\_at

string | null

required

When the request was approved

created\_at

string

required

When the request was created

updated\_at

string

required

When the request was last updated

target

object

required

The organization, database or keyspace the action applies to

Show child attributes

actor

object

required

The user who requested the action

Show child attributes

approved\_by

object | null

required

The admin who approved the request

Show child attributes
