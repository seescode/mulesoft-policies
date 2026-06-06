# Publishing a Custom Mule Policy to Anypoint Exchange

This guide documents every step required to build and publish a custom Mule policy to Exchange, including all the non-obvious configuration requirements discovered during the `response-example` policy.

---

## Prerequisites

- Java (JDK 8, 11, or 17)
- Apache Maven 3.x
- An Anypoint Platform account with a **Business Group**
- A **Connected App** (client credentials) configured in Anypoint Platform

---

## Step 1 — Configure the Connected App in Anypoint Platform

This is the most important step. Without the right scopes, the deploy will fail with a `403 Forbidden` or silently with a `502` error.

1. Go to **Anypoint Platform → Access Management → Connected Apps**
2. Create or select your connected app (type: **App acts on its own behalf**)
3. Add **all** of the following scopes:
   - **Exchange Contributor** — required to publish any asset
   - **Exchange Administrator** — required specifically to publish `policy` type assets (without this you get `403 Forbidden`)
4. Copy the **Client ID** and **Client Secret** — you will need them in Step 2

> **Why Exchange Administrator is not enough on its own:** Publishing a `policy` asset type triggers Exchange's internal policy catalog service. This service requires elevated Exchange permissions beyond what `Exchange Contributor` alone grants.

---

## Step 2 — Configure `~/.m2/settings.xml`

The `exchange-mule-maven-plugin` (injected by the Mule Maven Plugin) uses Maven server credentials. The connected app credentials **must** be in a `<server>` block — they cannot be in a `<profile>` as Maven properties.

The password format uses MuleSoft's special `~~~Client~~~` pattern:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.1.0"
          xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
          xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.1.0 http://maven.apache.org/xsd/settings-1.1.0.xsd">

    <servers>
        <server>
            <id>mulesoft</id>
            <username>~~~Client~~~</username>
            <password>YOUR_CLIENT_ID~?~YOUR_CLIENT_SECRET</password>
        </server>
    </servers>

    <profiles>
        <profile>
            <id>archetype-repository</id>
            <repositories>
                <repository>
                    <id>archetype</id>
                    <name>Mule Repository</name>
                    <url>https://repository.mulesoft.org/nexus/content/repositories/public</url>
                </repository>
            </repositories>
        </profile>
    </profiles>

</settings>
```

**Key rules:**
- The `<id>` in `<server>` must exactly match the `<id>` used in `<distributionManagement>` and `<repositories>` in `pom.xml` (`mulesoft` in this guide)
- The username is literally `~~~Client~~~` — do not replace it
- The password is `clientId~?~clientSecret` with a literal `~?~` separator

---

## Step 3 — Project Structure

```
response-example/
├── pom.xml
├── custom-response-policy.yaml      ← Policy UI definition (API Manager config parameters)
├── mule-artifact.json               ← Mule runtime metadata
└── src/
    └── main/
        └── mule/
            └── template.xml         ← Handlebars policy logic template
```

The `mule-maven-plugin` with `mule-policy` packaging automatically:
- Bundles `template.xml` and `mule-artifact.json` into the JAR
- Attaches `custom-response-policy.yaml` as a `policy-definition` artifact
- Invokes the `exchange-mule-maven-plugin` to publish everything to Exchange

---

## Step 4 — `pom.xml`

### Critical requirements

| Requirement | Why it matters |
|---|---|
| `<groupId>` must be your **organization UUID** | Exchange rejects any other groupId with: *"The groupId 'X' is invalid. It must be your organization UUID"* |
| `<version>` must be a **stable release** (e.g. `1.0.0`), not `-SNAPSHOT` | SNAPSHOT versions cause a `502` crash in Exchange's policy catalog service during publishing |
| `<distributionManagement>` `<id>` must match the `<server>` `<id>` in `settings.xml` | Mismatch causes `401 Unauthorized` |
| `<repositories>` Exchange entry `<id>` must also match the server ID | The `exchange-mule-maven-plugin` uses the repository ID to look up credentials for pre-deploy checks |

### Complete `pom.xml`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>

    <groupId>YOUR_ORG_UUID</groupId>
    <artifactId>custom-response-policy</artifactId>
    <version>1.0.0</version>
    <packaging>mule-policy</packaging>

    <name>Custom Response Policy</name>

    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <app.runtime>4.9.0</app.runtime>
        <mule.maven.plugin.version>4.3.0</mule.maven.plugin.version>
    </properties>

    <build>
        <plugins>
            <plugin>
                <groupId>org.mule.tools.maven</groupId>
                <artifactId>mule-maven-plugin</artifactId>
                <version>${mule.maven.plugin.version}</version>
                <extensions>true</extensions>
            </plugin>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-deploy-plugin</artifactId>
                <version>3.1.1</version>
            </plugin>
        </plugins>
    </build>

    <distributionManagement>
        <repository>
            <id>mulesoft</id>
            <name>Anypoint Exchange</name>
            <url>https://maven.anypoint.mulesoft.com/api/v3/organizations/YOUR_ORG_UUID/maven</url>
        </repository>
    </distributionManagement>

    <repositories>
        <repository>
            <id>mulesoft</id>
            <name>Anypoint Exchange</name>
            <url>https://maven.anypoint.mulesoft.com/api/v3/maven</url>
            <layout>default</layout>
        </repository>
        <repository>
            <id>mulesoft-releases</id>
            <name>MuleSoft Releases Repository</name>
            <url>https://repository.mulesoft.org/releases/</url>
            <layout>default</layout>
        </repository>
    </repositories>

    <pluginRepositories>
        <pluginRepository>
            <id>mulesoft-releases</id>
            <name>MuleSoft Releases Repository</name>
            <layout>default</layout>
            <url>https://repository.mulesoft.org/releases/</url>
            <snapshots>
                <enabled>false</enabled>
            </snapshots>
        </pluginRepository>
    </pluginRepositories>

</project>
```

Replace `YOUR_ORG_UUID` with your Anypoint organization UUID (found at **Access Management → Organization → Organization ID**).

> **Note on `mule-http-policy-transform-extension`:** The MuleSoft docs show this as a `<dependency>` in pom.xml. Do **not** add it. The artifact's transitive dependencies live behind MuleSoft's private EE repository and cannot be resolved publicly. The extension is bundled in the API Gateway runtime and does not need to be downloaded at build time for `mule-policy` packaging — the template is a Handlebars text file, not executed Mule code.

---

## Step 5 — `custom-response-policy.yaml`

This file controls what parameters appear in API Manager's UI when the policy is applied to an API.

```yaml
id: custom-response-policy
name: Custom Response Policy
description: Modifies the payload and/or the status code when some condition is met.
category: Custom
type: custom
resourceLevelSupported: true
encryptionSupported: false
standalone: true
requiredCharacteristics: []
providedCharacteristics: []
configuration:
  - propertyName: evaluateInRequest
    name: Evaluate in the request
    description: If the condition should be evaluated in the request.
    type: boolean
    optional: true
    defaultValue: false
  - propertyName: requestCondition
    name: Request Condition
    description: DataWeave expression evaluated to determine if the request should be modified.
    type: expression
    optional: true
    sensitive: false
    allowMultiple: false
    dependsOnKey: evaluateInRequest
    dependsOnValue: true
  - propertyName: evaluateInResponse
    name: Evaluate in the response
    description: If the condition should be evaluated in the response.
    type: boolean
    optional: true
    defaultValue: false
  - propertyName: responseCondition
    name: Response Condition
    description: DataWeave expression evaluated to determine if the response should be modified.
    type: expression
    optional: true
    sensitive: false
    allowMultiple: false
    dependsOnKey: evaluateInResponse
    dependsOnValue: true
  - propertyName: mergeBothConditions
    name: Merge both conditions
    description: Require both request and response conditions to be met (AND logic). When unchecked, either condition triggers the modification (OR logic).
    type: boolean
    optional: true
    defaultValue: false
  - propertyName: statusCode
    name: Status Code
    type: int
    minimumValue: 0
    maximumValue: 999
    description: HTTP status code to return when the condition is met.
    optional: true
    sensitive: false
    allowMultiple: false
  - propertyName: payload
    name: Payload
    type: expression
    description: Expression that sets the response body when the condition is met.
    optional: true
    sensitive: false
    allowMultiple: false
```

**Notes:**
- The YAML filename must match the `<artifactId>` in `pom.xml`
- `dependsOnKey`/`dependsOnValue` hides a field in the UI unless the referenced boolean is checked
- Exchange auto-generates a `#%Policy Definition 0.1` formatted YAML and a JSON Schema from this file during publishing

---

## Step 6 — `mule-artifact.json`

```json
{
  "name": "custom-response-policy",
  "minMuleVersion": "4.3.0",
  "supportedJavaVersions": ["8", "11", "17"]
}
```

> The `mule-maven-plugin` regenerates this file during packaging. The generated version inside the JAR will have additional fields (classloader config, bundle descriptor, etc.) added by the plugin. The `supportedJavaVersions` field may not carry through to the generated version — this is a known plugin behaviour and does not affect Exchange publishing.

---

## Step 7 — `src/main/mule/template.xml`

This is a Handlebars template. The `{{...}}` expressions are resolved at policy apply-time (when the policy is applied to an API in API Manager), not at build time.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<mule xmlns="http://www.mulesoft.org/schema/mule/core"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xmlns:http-policy="http://www.mulesoft.org/schema/mule/http-policy"
      xmlns:http-transform="http://www.mulesoft.org/schema/mule/http-policy-transform"
      xsi:schemaLocation="
        http://www.mulesoft.org/schema/mule/core http://www.mulesoft.org/schema/mule/core/current/mule.xsd
        http://www.mulesoft.org/schema/mule/http-policy http://www.mulesoft.org/schema/mule/http-policy/current/mule-http-policy.xsd
        http://www.mulesoft.org/schema/mule/http-policy-transform http://www.mulesoft.org/schema/mule/http-policy-transform/current/mule-http-policy-transform.xsd">

    <http-policy:proxy name="{{policyId}}">
        <http-policy:source propagateMessageTransformations="true">

            {{#if evaluateInRequest}}
            <set-variable variableName="requestConditionMet" value="{{{requestCondition}}}" />
            {{/if}}

            <http-policy:execute-next/>

            {{#if evaluateInResponse}}
            <set-variable variableName="responseConditionMet" value="{{{responseCondition}}}" />
            {{/if}}

            <choice>
                {{#if mergeBothConditions}}
                <when expression="#[(vars.requestConditionMet default false) and (vars.responseConditionMet default false)]">
                    {{#if statusCode}}
                    <set-variable variableName="statusCode" value="{{statusCode}}" />
                    {{/if}}
                    {{#if payload}}
                    <set-variable variableName="payload" value="{{{payload}}}" />
                    {{/if}}
                    <http-transform:set-response statusCode="#[vars.statusCode default attributes.statusCode]">
                        <http-transform:body>#[vars.payload default payload]</http-transform:body>
                        <http-transform:headers>#[attributes.headers]</http-transform:headers>
                    </http-transform:set-response>
                </when>
                {{else}}
                <when expression="#[(vars.requestConditionMet default false) or (vars.responseConditionMet default false)]">
                    {{#if statusCode}}
                    <set-variable variableName="statusCode" value="{{statusCode}}" />
                    {{/if}}
                    {{#if payload}}
                    <set-variable variableName="payload" value="{{{payload}}}" />
                    {{/if}}
                    <http-transform:set-response statusCode="#[vars.statusCode default attributes.statusCode]">
                        <http-transform:body>#[vars.payload default payload]</http-transform:body>
                        <http-transform:headers>#[attributes.headers]</http-transform:headers>
                    </http-transform:set-response>
                </when>
                {{/if}}
                <otherwise/>
            </choice>

        </http-policy:source>
    </http-policy:proxy>

</mule>
```

**Key template notes:**
- `{{{triplebraces}}}` renders the value without HTML escaping — required for DataWeave expressions that contain `<`, `>`, `"` characters
- `{{doublebraces}}` renders with HTML escaping — safe for simple values like `statusCode`
- The `{{#if mergeBothConditions}}...{{else}}...{{/if}}` block generates exactly one `<when>` clause at runtime — either the AND or the OR version, not both
- `{{policyId}}` is a built-in Handlebars variable injected by the API Gateway at apply-time

---

## Step 8 — Deploy

```bash
mvn clean deploy
```

Run this from the `response-example/` directory. Expected output on success:

```
[INFO] Publication status: completed
[INFO]   Your asset has been successfully published to Exchange.
[INFO]   You can check it at: https://anypoint.mulesoft.com/exchange/YOUR_ORG_UUID/custom-response-policy/1.0.0
[INFO] BUILD SUCCESS
```

---

## Errors Encountered and Fixes

| Error | Root Cause | Fix |
|---|---|---|
| `401 Unauthorized` on pre-deploy check | Server `<id>` in `settings.xml` didn't match repository `<id>` in `pom.xml` | Align all three IDs: `<server><id>`, `<distributionManagement><repository><id>`, and `<repositories><repository><id>` |
| `The groupId 'com.mycompany' is invalid` | Exchange requires the groupId to be the org UUID | Set `<groupId>` to your organization UUID |
| `403 Forbidden` on publish | Connected app missing Exchange Administrator scope | Add **Exchange Administrator** scope to the connected app in Access Management |
| `502` with `"An unexpected error has occurred"` | Exchange's policy catalog service crashes on SNAPSHOT versions | Use a stable version (`1.0.0`) instead of `1.0.0-SNAPSHOT` |
| `Could not find artifact mule-http-policy-transform-extension` | Transitive deps behind MuleSoft's private EE repo | Remove the dependency entirely — the extension is provided by the API Gateway runtime |

---

## Versioning for Future Releases

Exchange does not allow re-publishing an existing version. To publish an update:

1. Increment the version in `pom.xml` (e.g. `1.0.1`, `1.1.0`)
2. Run `mvn clean deploy` again

Always use stable versions (no `-SNAPSHOT` suffix).
