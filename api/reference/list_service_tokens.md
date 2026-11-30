---
url: https://planetscale.com/docs/api/reference/list_service_tokens
title: "List_service_tokens"
description: ""
access_date: 2026-11-30T11:59:56.343Z
current_date: 2026-11-30T11:59:56.343Z
---

GET

/

organizations

/

{organization}

/

service-tokens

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

The name of the organization

#### Query Parameters

page

integer

default:1

If provided, specifies the page offset of returned results

per\_page

integer

default:25

If provided, specifies the number of returned results

#### Response

Returns the organization's service tokens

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
