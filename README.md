# salesforce-java-tools

Working with the Salesforce Partner API and Enterprise API can be a **pain**. Although we're old school and appreciate some of the benefits of strongly-typed SOAP contracts, it's easy to wind up with a solution that's brittle and not resilient.

salesforce-java-tools is the backbone of all our deep Salesforce integrations within the [Impact Nucleus](https://github.com/Scenic-Route-Systems/nucleus-engine/) engine. In particular, <a href="https://github.com/Scenic-Route-Systems/salesforce-java-tools/blob/master/src/main/java/com/impactupgrade/integration/sfdc/SFDCPartnerAPIClient.java">SFDCPartnerAPIClient</a> supports all the bells-and-whistles and hardening we require: mapping between Partner API and Enterprise API objects, batched actions, retries, paging, session/connection caching, and DRY helper methods.

## Scenic Route Systems

[Scenic Route Systems](https://scenicroute.systems/) is a software engineering and data company that partners with nonprofits and people-serving businesses. We provide tech-for-humans, making the complex simple so organizations can focus on impact. FOCUS AREAS: integration, automation, databases & CRMs, data-intensive software development, at-scale systems, long-term partnerships, and consulting. We'd love to serve you!

## Usage

Add the following Maven dependency:

```xml
<dependency>
    <groupId>com.impactupgrade.integration</groupId>
    <artifactId>salesforce-java-tools</artifactId>
    <version>1.1.0-SNAPSHOT</version>
</dependency>
```

Code example:

```java
SFDCPartnerAPIClient client = new SFDCPartnerAPIClient(
    "<consumer key>",
    "<consumer secret>",
    "https://yourorg.my.salesforce.com" // your My Domain URL; "https://" is optional
);
List<SObject> contacts = client.queryList("SELECT Id, Name FROM Contact LIMIT 10");
```

## Salesforce Setup

Salesforce is retiring SOAP API `login()` (unavailable in API 65.0+, removed from all versions in Summer '27), so
username + password + token authentication no longer works. This library uses the **OAuth 2.0 Client Credentials flow** through
an **External Client App (ECA)** instead. The flow is server-to-server: no browser, sign-in, or consent screen. An admin
does the setup below once per org. The library then requests and renews access tokens automatically.

Every API call runs as one **integration user** (the ECA's "Run As" user), with that user's permissions and record
access.

### Prerequisites

- An org with API access: Enterprise, Unlimited, Performance, or Developer Edition. Professional Edition requires the
  paid API add-on. Nonprofit Power of Us orgs are Enterprise Edition.
- A System Administrator.
- The org's My Domain URL, from **Setup > My Domain > Current My Domain URL**. Ex: `https://yourorg.my.salesforce.com`,
  or `https://yourorg--sandboxname.sandbox.my.salesforce.com` for a sandbox. The generic `login.salesforce.com` and
  `test.salesforce.com` hosts **do not** work with this flow.

### Step 1: Create the Integration User

Use a dedicated user, not a person's account. A person's account breaks the integration when they leave or their access
changes, and attributes every integration change to them.

1. Confirm a **Salesforce Integration** license is available under **Setup > Company Information > User Licenses**.
   Enterprise, Unlimited, and Performance editions include five free.
2. **Setup > Users > New User**:
   - **User License:** `Salesforce Integration`
   - **Profile:** `Minimum Access - API Only Integrations`. API-only (no UI login), with no data access on its own.
   - **Email:** A shared mailbox an admin monitors, ex: `salesforce-integration@yourorg.org`. Salesforce sends
     verification codes here.
   - **Username:** Any unique, email-formatted value, ex: `integration@yourorg.org.prod`.
3. Save. On the user's detail page, under **Permission Set License Assignments**, click **Edit Assignments**, check
   **Salesforce API Integration**, and save.
4. Grant data access with a permission set:
   1. **Setup > Permission Sets > New.** Ex name: `Integration API Access`. Set **License** to `Salesforce API Integration`, the permission set license
      from step 3. The dropdown also lists the `Salesforce Integration` user license; selecting it causes assignment
      errors.
   2. Under **Object Settings**, grant Read/Create/Edit/Delete and field-level access on every object the integration
      uses.
   3. To read or update records regardless of ownership and sharing rules (typical for a sync), also grant
      **View All** and **Modify All** on those objects.
   4. Under **Manage Assignments**, assign the permission set to the integration user.

> If a needed object isn't available in a `Salesforce API Integration` permission set, or no Salesforce Integration
> licenses remain, use a dedicated user on a full `Salesforce` license. Grant the **API Enabled** system permission plus
> the same object access. Still not a person's account.

### Step 2: Create the External Client App

1. **Setup > External Client App Manager > New External Client App**.
2. **Basic Information:**
   - **External Client App Name:** Ex: `Java Integration`.
   - **Contact Email:** The admin's email address.
   - **Distribution State:** `Local`
3. **API (Enable OAuth Settings):**
   - Check **Enable OAuth**.
   - **Callback URL:** `https://localhost`. Required by the form, unused by this flow.
   - **OAuth Scopes:** Add only `Manage user data via APIs (api)`.
   - **Flow Enablement:** Check **Enable Client Credentials Flow** and accept the prompt.
   - Leave other security settings at their defaults.
4. Click **Create**.

### Step 3: Set the Run As User

1. On the new app, open the **Policies** tab and click **Edit**.
2. Under **OAuth Policies**, check **Enable Client Credentials Flow**, and set **Run As (Username)** to the integration
   user from Step 1.
3. Save.

### Step 4: Copy the Credentials

1. On the app's **Settings** tab, expand **OAuth Settings** and click **Consumer Key and Secret**.
2. Enter the verification code Salesforce emails to the admin.
3. Copy the **Consumer Key** (`clientId`) and **Consumer Secret** (`clientSecret`).

The consumer secret grants the integration user's access. Store it in a secrets store, never in source control.

New apps and policy changes take up to ~10 minutes to apply. Until then, token requests fail with `invalid_client`.

### Step 5: Verify

Request a token directly:

```bash
curl -s https://yourorg.my.salesforce.com/services/oauth2/token \
  --data-urlencode grant_type=client_credentials \
  --data-urlencode client_id='<consumer key>' \
  --data-urlencode client_secret='<consumer secret>'
```

Success returns JSON with `access_token` and `instance_url`.

#### Common Errors

- `invalid_client` / `invalid client credentials`: Wrong key or secret, or the app hasn't applied yet.
- `invalid_grant` / `no client credentials user enabled`: Client Credentials flow not enabled on the **Policies** tab,
  or no Run As user.
- `unsupported_grant_type` / `request not supported on this domain`: Using `login.salesforce.com` instead of the My
  Domain URL.
- `API_DISABLED_FOR_ORG`: The org's edition lacks API access.
- `INVALID_TYPE` / `INSUFFICIENT_ACCESS` on queries or DML: The permission set lacks that object or field.

A deactivated, frozen, or under-permissioned Run As user causes `invalid_grant` until fixed or replaced.

### Session Timeout

Access tokens follow the org's session timeout (**Setup > Session Settings**, default 2 hours). The library caches
connections for 15 idle minutes by default. Set `SFDC_SESSION_TIMEOUT_MIN` to the org's timeout to reduce token
requests, ex: `SFDC_SESSION_TIMEOUT_MIN=120`. On an expired session, the library fetches a new token and retries.

### Sandboxes

Repeat this setup in each org (production and every sandbox), using that org's My Domain URL. After a sandbox refresh,
confirm the integration user is active and still the Run As user, then re-copy the consumer key and secret.

### Upgrading from 1.0.x

Constructor arguments changed from `(username, password, url)` to `(clientId, clientSecret, myDomainUrl)`.

`login()` still returns a `LoginResult` for Bulk and Metadata API use, populating only session ID, partner and metadata
server URLs, and user ID.

## How to Deploy a Snapshot

1. Add the following to ~/.m2/settings.xml
```xml
<server>
  <id>ossrh</id>
  <username>USERNAME</username>
  <password>PASSWORD</password>
</server>
```
2. mvn clean deploy

## How to Deploy a Release

1. Add the following to ~/.m2/settings.xml
```xml
<server>
  <id>central</id>
  <username>USERNAME</username>
  <password>PASSWORD</password>
</server>
```
2. mvn versions:set -DnewVersion=1.2.3.Final
3. git add .
4. git commit -m "1.2.3.Final release"
5. git tag 1.2.3.Final
6. mvn clean deploy -P release
7. mvn versions:set -DnewVersion=1.2.4-SNAPSHOT
8. git add .
9. git commit -m "1.2.4-SNAPSHOT"
10. git push origin master 1.2.3.Final

## License

Licensed under the GNU AFFERO GENERAL PUBLIC LICENSE V3 (GNU AGPLv3). See agpl-3.0.txt for more information.
