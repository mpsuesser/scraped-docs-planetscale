---
url: https://planetscale.com/docs/api/reference/list_shards
title: "List_shards"
description: ""
access_date: 2026-11-29T18:50:45.399Z
current_date: 2026-11-29T18:50:45.399Z
---

List shards for a Neki branch

GET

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

shards

List shards for a Neki branch

#### Authorizations

Authorization

string

header

required

The access token received from the authorization server in the OAuth 2.0 flow.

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

#### Query Parameters

page

integer

default:1

If provided, specifies the page offset of returned results

per\_page

integer

default:25

If provided, specifies the number of returned results

Exclude shards in this configuration profile

q

string

Search shards by name, display name, or configuration profile

#### Response

Returns shards for the branch

current\_page

integer

required

The current page number

per\_page

integer

required

The maximum number of results per page

The next page number, or null when this is the last page

The next page of results, or null when this is the last page

prev\_page

integer | null

required

The previous page number, or null when this is the first page

prev\_page\_url

string | null

required

The previous page of results, or null when this is the first page

total\_count

integer

required

The total number of matching results

total\_pages

integer

required

The total number of pages of matching results

data

object\[\]

required

Show child attributes
