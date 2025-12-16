Awesome — below are **two ready-to-use patterns** for **Logic Apps Standard**:

1. **HTTP → Dataverse Web API** (token + GET/POST/PATCH + paging + 429 handling)
2. **Dataverse Connector** equivalent (List rows + Create/Update)

I’m using the official Dataverse Web API endpoint format (`…/api/data/v9.2`) and the official throttling guidance (**429 includes `Retry-After`**). ([[Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/web-api-types-operations?utm_source=chatgpt.com)][1])

---

# 1) Logic Apps Standard using HTTP (Dataverse Web API)

## A. Prereqs (one-time)

* Dataverse Web API endpoint looks like:
  `https://<org>.api.crm.dynamics.com/api/data/v9.2` ([[Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/web-api-types-operations?utm_source=chatgpt.com)][1])
* Register an Entra ID app (client credentials) and grant it access to Dataverse (app user / roles). Authentication to Dataverse uses OAuth. ([[Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/authenticate-oauth?utm_source=chatgpt.com)][2])

> In practice: create an **Application User** in Dataverse for your app/service principal and assign a security role (least privilege).

---

## B. Step 1 — Get an access token (Client Credentials)

Add an **HTTP** action: **“Get Token”**

**Method:** `POST`
**URI:**
`https://login.microsoftonline.com/<TENANT_ID>/oauth2/v2.0/token`

**Headers:**

* `Content-Type: application/x-www-form-urlencoded`

**Body (x-www-form-urlencoded):**

```
client_id=<CLIENT_ID>
&client_secret=<CLIENT_SECRET>
&grant_type=client_credentials
&scope=https://<org>.crm.dynamics.com/.default
```

**Parse JSON** (optional) on response to get:

* `access_token`

> Dataverse Web API requires OAuth auth. ([[Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/authenticate-oauth?utm_source=chatgpt.com)][2])

---

## C. Step 2 — GET rows (with $select / $filter)

Add **HTTP** action: **“List Accounts”**

**Method:** `GET`
**URI:**

```
https://<org>.api.crm.dynamics.com/api/data/v9.2/accounts?$select=accountid,name&$top=5000
```

**Headers:**

* `Authorization: Bearer @{body('Get_Token')?['access_token']}`
* `Accept: application/json`
* `OData-MaxVersion: 4.0`
* `OData-Version: 4.0`

### Paging (nextLink)

Dataverse will return `@odata.nextLink` when there are more rows. Use a loop:

* Initialize variable: `nextLink` = first request URI
* **Until** `empty(variables('nextLink'))`:

  * HTTP GET to `@{variables('nextLink')}`
  * Append `body('HTTP')?['value']` to an array variable
  * Set `nextLink` to: `body('HTTP')?['@odata.nextLink']`

---

## D. Step 3 — Create / Update (POST / PATCH)

### Create

**POST**:
`https://<org>.api.crm.dynamics.com/api/data/v9.2/accounts`

Body:

```json
{
  "name": "Contoso Ltd"
}
```

### Update

**PATCH**:
`https://<org>.api.crm.dynamics.com/api/data/v9.2/accounts(<GUID>)`

Body:

```json
{
  "name": "Contoso Ltd - Updated"
}
```

---

## E. Step 4 — Handle throttling (429) properly

Dataverse throttling returns **429** and includes a **Retry-After (seconds)** header. ([[Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/api-limits?utm_source=chatgpt.com)][3])

### Option 1 (simple): built-in retry policy on the HTTP action

In the HTTP action settings, set **Retry Policy = Exponential** (Logic Apps supports exponential retry). ([[Microsoft Learn](https://learn.microsoft.com/en-us/azure/logic-apps/error-exception-handling?utm_source=chatgpt.com)][4])
This is “good enough” for many cases.

### Option 2 (best): custom 429 handler using Retry-After

* Put your Dataverse HTTP call in a **Scope**
* Configure **Run after** → on failure:

  * If status code = 429:

    * **Delay** for `Retry-After` seconds (read from headers)
    * Retry the same request

(Conceptually: “respect Retry-After”. Dataverse explicitly tells you how long to wait. ([[Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/api-limits?utm_source=chatgpt.com)][3]))

---

## F. Bonus: Batch for performance ($batch)

If you need lots of creates/updates, use **Web API batch** to reduce round trips. ([[Microsoft Learn](https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/execute-batch-operations-using-web-api?utm_source=chatgpt.com)][5])
This is one of the biggest advantages of HTTP over the connector.

---

# 2) Logic Apps Standard using the Dataverse Connector (Equivalent)

## A. List rows

Action: **Dataverse → List rows**

* Table name: `Accounts`
* Select columns: `accountid,name`
* Filter rows (OData): `statecode eq 0`
* Top count: `5000`
* Turn on **Pagination** in settings (set threshold)

## B. Create row

Action: **Dataverse → Add a new row**

* Table: Accounts
* Name: `Contoso Ltd`

## C. Update row

Action: **Dataverse → Update a row**

* Table: Accounts
* Row ID: `accountid`
* Fields to update

## D. Retry

Connector actions also have retries, but you typically get **less control** than with raw HTTP (especially around `Retry-After`).

---

# Which should you pick (for your “Standard + 20+ consumers”)?

* If you need **cost control + performance + APIM friendliness + batch** → **HTTP Web API**
* If you need **speed of build / low-code CRUD** and volumes are moderate → **Dataverse Connector**

Given you have **20+ internal + external consumers**, most teams standardize on **APIM → Logic Apps Standard → Dataverse Web API (HTTP)** for governance and scalability, then use the connector only for quick/simple workflows.

If you tell me your **Dataverse environment URL** pattern (just the `<org>` part) and whether you want **secret-based auth or certificate-based**, I’ll paste a **copy/paste-ready Logic App Standard workflow skeleton** (with variables + loops + scopes) you can import and adapt.

[1]: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/web-api-types-operations?utm_source=chatgpt.com "Web API types and operations - Dataverse"
[2]: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/authenticate-oauth?utm_source=chatgpt.com "Use OAuth authentication with Microsoft Dataverse"
[3]: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/api-limits?utm_source=chatgpt.com "Service protection API limits - Power Apps"
[4]: https://learn.microsoft.com/en-us/azure/logic-apps/error-exception-handling?utm_source=chatgpt.com "Handle errors and exceptions in Azure Logic Apps"
[5]: https://learn.microsoft.com/en-us/power-apps/developer/data-platform/webapi/execute-batch-operations-using-web-api?utm_source=chatgpt.com "Execute batch operations using the Web API"