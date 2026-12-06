# Saved details and secure forms

Use the current connected Secrets schemas. Discover value-free metadata with
`get_secret_footprint` before filling a payment or non-payment form, without
requiring a checkout session. Discover current templates and field keys with
`list_secrets`, `includeTemplates: true`, even when no item exists.
Follow the footprint's bounded-page/excerpt instructions; widen a narrow literal
search before concluding that a matching person, account or field is absent.

Match entity/person, semantic role, field meaning and script/transliteration,
not just a similar label. Me owns the user's Personal profile, Passport and
Address; Passenger and Traveler describe use roles. Preserve an existing
custom title. Prefer a clear task-compatible match and its current reuse
policy. Ask once by name for material ambiguity or consent, not for values
that discovery already establishes are available. Chat context does not skip
discovery. For transfers, resolve address, network and asset together.

## Use the saved Secrets snapshot first

Read the snapshot supplied at task start when available. Identify whose
details the task needs, then use each record's description, type, and scope to
decide if it applies. Preserve the user's original description. Treat it as
evidence about intended use within the current task and reuse policy.

If the snapshot is missing, a literal search has no match, or more candidates
could fit, use a targeted footprint by entity or metadata with the actual URL
and purpose. Follow the cursor with unchanged filters when needed. If an
excerpt could change the choice or the item appears in
`detailsRequiredSecretIds`, read its full metadata with `get_secret`.
An unavailable read or a partial page does not establish that details are
absent. Obtain a current scoped footprint before selecting exact revisions
and releasing values.

## Delivery details

Use the supplied city, neighborhood or postcode while it supports the next
useful step. When a merchant requires a more precise destination to verify
food delivery, groceries, shipping, a delivery quote or checkout, call
`get_secret_footprint` with the observed merchant URL and exact purpose before
asking for the address. For example, use “Check delivery coverage at this
merchant” for a coverage check. Match the saved Postal address
(`address.postal`) to the intended recipient and current destination. Ask once
by safe item name or area if the match is materially ambiguous. Use the current
destination for a different recipient, gift or temporary stay.

Use `resolve_browser_form_values` with that same merchant URL and purpose.
Request only the exact fields the merchant needs, retaining matching saved
fields and collecting only missing ones in the secure form. Present its returned
approval once when required. After approval, replay the unchanged resolver in
the same task and use its ready values only in the authorized controls. If the
request is declined, continue with area-level research if useful or report the
coverage blocker. Keep address values out of chat and research queries. Consent
for a coverage check is scoped to that use. Checkout, a different merchant and
payment follow their own applicable approval rules.

## Named transfer recipients

For “send USDC on Base to Sam”, consult the snapshot and match Sam's entity
before selecting any wallet. Use the item description to judge which of Sam's
`address.crypto` records fits. A wallet saved under Me or another recipient
is irrelevant even if its type, asset, or network matches. Two plausible
people named Sam require one name or context clarification before any value
release. A saved network or asset conflict requires clarification before
payment. For a usable wallet, materialize the exact address, network and asset
with the intended entity binding and use the authorized tuple for the
transfer. A complete tuple explicitly supplied for this transfer needs no
Secrets lookup.

For a missing receiving address, show the existing secure Crypto recipient
form. Discover `address.crypto` with `list_secrets` and use the typed
`resolve_browser_form_values` mapping below. Use the current Nuncio wallet
page as the URL for both the footprint and resolver, with the same purpose.
When an exact recipient search finds no usable saved fields, go directly to
the form with one empty candidate assembly
`[{ "selections": [], "entityBindings": [], "targetBindings": [] }]`.
Keep compatible saved selections only from that recipient and map every
requested field. Let the resolver collect only missing details. Keep an asset or network already supplied for this transfer as a task fact.
Bind a known entity or propose the recipient's explicit name when available. Present the returned request once and continue
the same resolver after the recorded decision. Tell the owner to choose
**Use once** for transfer-only collection. Collect the address in the secure
form and verify its network and asset with the authorized transfer before use.

Use a pasted address for that transfer and omit it from chat replies and
labels. Once settlement is confirmed, offer once to save it as a Crypto
recipient Secret if it was supplied in chat and is not already saved. Use a
value-free prompt such as “Save this Base USDC recipient in Secrets for future
transfers?” Call `save_secret` only after the owner's explicit opt-in, with
the exact address, network and asset used and the intended recipient entity.
A pending, canceled, expired or reverted transfer never triggers this offer.

### National and international identity documents

Before requesting a passport number, inspect the merchant's rendered document
type and accepted options, then match the intended person's saved document
metadata. A route, nationality or generic “Passport” label does not establish
which document is required.

| Merchant document type | Secrets template | Number fields |
| --- | --- | --- |
| International/travel passport; Russian “Заграничный паспорт” | `identity.passport` | `templateFieldKey: "passport_number"` |
| National ID or internal/domestic passport; Russian “Паспорт РФ” or “Внутренний паспорт” | `identity.national_id` | `templateFieldKey: "document_number"`: the complete number, including series when the document has one |

Use a suitable saved document that the merchant accepts, selecting its matching
document-type option and re-observing the form when needed. Keep its number,
Full name (`legal_name`), sex, issuer and issue/expiry dates tied to that same
document when available. “Паспорт РФ” is a National ID; do not select or collect
an international passport merely to get its sex or satisfy a generic passport
recipe. National ID has one complete `document_number`; never create a separate
Series field or a second request for that part. An incomplete
international passport does not rule out a usable national/internal document;
check the accepted types before collecting a missing number. If the type remains
materially ambiguous, clarify that type once before collecting or filling.

### Country-first National ID and driving licence forms

Discover the selected template's `countryField`, `countryLayouts` and current
field definitions. National ID and driver's licence forms begin with Issuing
country; an unknown country is selected inside that same request, then its
layout appears. Other countries use the generic layout. Keep the original
resolver, logical-field mapping and `clientRequestId` after country selection
and Save. A known saved country remains its approved read-only binding; never
ask for it again just to select a layout. Issuing country is not nationality
or residence and must not be inferred from the journey.

US National ID means a state-issued non-driver ID with its issuing jurisdiction,
not SSN or a passport. Keep State ID number and the separate card Document
Number distinct. For Indonesia, retain the actual SIM number: an older licence
must not inherit the KTP NIK merely because new licences can use NIK. For UAE,
keep Emirates ID, its separate Card number, licence number and Traffic code/file
number distinct. Do not derive birth date, sex or expiry from number segments.
Use the name printed on the selected document with its required script.

The default layout is not the registry of valid requested fields. Map a genuine
merchant requirement to its registered country-applicable key even if omitted
from the default form, such as a German CAN (`templateFieldKey: "access_number"`). Optional extras
stay optional and never expand the approved resolver output. Partial saved
items remain usable; do not recollect the number, add a Series field, switch
to a custom group or request another passport because the country was unknown.

### Names and required script

Match the name to the actual document and rendered form. A Latin Personal
profile can suit an international form while a Russian internal-passport form
may require Cyrillic. Before recollecting names, check the selected document's
saved Full name and any suitable profile variant. Metadata saying `legal_name`
exists does not establish its script or release its value: request that exact
field under the current policy, then inspect the authorized result.

Use a compatible document name. Split it into given/family/middle controls only
when the order and parts are unambiguous; do not guess compound surnames or
invent reverse transliteration. An absent optional patronymic stays absent.
If suitable spelling or a required distinction is genuinely missing, collect
only that requirement through the current typed Secrets form/correction flow.
Preserve a Latin profile rather than overwriting it for one domestic form.
Describe an observed field requirement, not “your name is wrong”; do not claim
the merchant rejected Latin unless its rendered validation establishes that.

## Saved document photos and portraits

Photos are optional `file` fields on the same person's saved record:
`identity.passport.document_photo`, National ID/licence front and back photo fields, and `profile.person.portrait`. Match the actual requested document
and side; a portrait is a separate website profile photo, never a substitute for
an ID scan, live selfie, camera capture or liveness check.

Discover and select the exact photo field through the normal footprint and
`materialize_secrets`/form resolver, preserving the record revision and its reuse
permissions. A ready result includes `file` with the original `url`, `filename`,
MIME type, byte size and expiry. Use the host's supported file upload mechanism
for that exact website. Hosted browsing offers `browser_upload_photo` with the
current visible upload control's snapshot `target` and released `file.url` and
`file.filename`. It supplies the file; observe the website acknowledgement and
validation before continuing. Submission retains its existing task authority.

If a photo is missing, direct the owner to Attach photo in that record's Secrets
editor and Save, then rediscover it. Photo upload is not a text collection:
never ask for base64, invent an image URL, or paste an opaque photo reference into
a text field. Keep original images and download credentials out of chat/logs and
unrelated sites. Expired links require a fresh authorized release through the
same task; keep the payment operation and checkout. A timeout may follow an
already-started upload: inspect the current page before trying again. Report an
unsupported host upload capability and use the existing human handoff when needed.

## Select saved fields and map the form

Materialize exact selected secret revisions and field IDs through
`materialize_secrets` or the current `resolve_browser_form_values`
workflow. Metadata CRUD is value-free; request/status reads do not release
protected data. Secrets consent authorizes only that use, not payment or
submission. Retain selected entities, secret revisions and the typed collection
through a multi-field/batch continuation; replay the unchanged resolver as
directed rather than dropping previously resolved fields or starting siblings.

Inspect the complete current form first, then put all known compatible fields
across its people, profiles and documents in one resolver/materialization batch
for one saved-details review. Include the selected document's name/sex when the
form needs them; do not request each document or number part in successive
approvals. Reuse the ready batch throughout this form. A genuinely new field
or expired release follows the owning service's policy, never a blanket restart.

Reuse suitable ready fields, including Title from Personal profile. Incomplete
items are valid; a missing Passport does not make saved profile fields missing.
Use task-provided details where no usable saved match exists. Collection uses
the returned secure form/editor; optional template extras stay in its UI.

| Resolver input | Meaning |
| --- | --- |
| `candidateAssemblies.selections` | Exact saved secret revisions and requested field IDs. Keep partial matches. |
| `targetBindings` | Map each saved source to its requested `fields[].fieldKey`, never a browser snapshot ref. |
| `entityBindings` | Bind only groups used by saved selections in that assembly. |
| `collectionGroups` | One template per group; map every requested field once, including saved fields. The service derives missing inputs. Missing-only groups identify their person here. |
| `collectionGroups.target` | Proposed Save/update target; it does not select saved values. |

New operations use `collectionMappingScope: form/v1`; replays keep their
original mapping and identity. Only a new form with no usable selected saved
fields uses an empty assembly. A service-issued different-details decision keeps
the original assembly/body; its continuation below chooses fresh collection.
Custom groups cover only
requirements no current template fits; missing values or invalid mappings are
not reasons to replace typed collection.

For a named person without an owned entity, propose that explicit name with
`collectionGroups.newEntity: {type: "person", displayName}` on their groups,
without `entityId` or an update target. Use once creates no entity/secret; only
reviewed Save persists the destination. Keep each person's roles bound separately;
never infer passport sex from Title, nationality from residence, or a person
from an secret name. For research needing age, `get_secret_profile_context` with
the intended entity and travel-date `asOfDate` can supply age without a birth date.

### Name secrets for their purpose

Suggest an editable `secretName` and `description` for each savable group in
`resolve_browser_form_values.collectionGroups`. Use the template and field
roles to infer what the whole saved item represents and when it could be reused.
A form that requests only a postcode can still save a **Postal address** with
**Address details for forms that ask for my postal address.** Use the plain
template name when it fits, and use the person's own wording or a lasting
distinction when known. **Home address** fits an address identified as home.
**Omni Gym login** fits an account tied to that service. Describe its future use
briefly. Keep one-off booking context and secret values out of these suggestions.
For a compatible existing item, keep its saved metadata unless the user
requests a change. Replay the exact original resolver inputs on continuation.
The suggestions are optional and Use once works without them.

### Partial-saved travel example

Synthetic `resolve_browser_form_values` input: Iris has saved Title and passport
number; Me supplies the booking phone. Only Iris's passport expiry and the
contact postcode are missing. All IDs/revisions come from the same footprint in
a real call; template keys/versions and phone options come from current discovery.

```json
{
  "taskId": "10000000-0000-4000-8000-000000000001",
  "clientRequestId": "selected-travel-form-1",
  "footprintRevision": "fp-example-1",
  "pageUrl": "https://flight-fixture.example.test/traveler",
  "purpose": "Prepare selected traveler and booking contact",
  "groups": [{"groupRef":"traveler-profile"},{"groupRef":"traveler-passport"},{"groupRef":"contact"},{"groupRef":"contact-address"}],
  "fields": [
    {"fieldKey":"traveler_title","label":"Iris: Title","inputType":"select","groupRef":"traveler-profile"},
    {"fieldKey":"passport_number","label":"Iris: Passport number","inputType":"password","groupRef":"traveler-passport"},
    {"fieldKey":"passport_expiry","label":"Iris: Passport expiry","inputType":"date","groupRef":"traveler-passport"},
    {"fieldKey":"contact_phone","label":"Booking contact phone","inputType":"tel","groupRef":"contact","phoneTargets":[
      {"targetRef":"phone_national","label":"Phone number","projection":"national"},
      {"targetRef":"phone_country","label":"Telephone country","projection":"country","options":[{"country":"US","value":"UnitedStates"},{"country":"SG","value":"Singapore"}]}
    ]},
    {"fieldKey":"contact_postcode","label":"Contact postcode","inputType":"text","groupRef":"contact-address"}
  ],
  "collectionMappingScope": "form/v1",
  "collectionGroups": [
    {"groupRef":"traveler-profile","templateKey":"profile.person","templateVersion":1,"entityId":"20000000-0000-4000-8000-000000000002","fields":[{"requestFieldKey":"traveler_title","templateFieldKey":"title"}]},
    {"groupRef":"traveler-passport","templateKey":"identity.passport","templateVersion":1,"entityId":"20000000-0000-4000-8000-000000000002","fields":[{"requestFieldKey":"passport_number","templateFieldKey":"passport_number"},{"requestFieldKey":"passport_expiry","templateFieldKey":"expiry_date"}]},
    {"groupRef":"contact","templateKey":"profile.person","templateVersion":1,"entityId":"20000000-0000-4000-8000-000000000001","fields":[{"requestFieldKey":"contact_phone","templateFieldKey":"phone"}]},
    {"groupRef":"contact-address","templateKey":"address.postal","templateVersion":1,"entityId":"20000000-0000-4000-8000-000000000001","secretName":"Postal address","description":"Address details for forms that ask for my postal address.","fields":[{"requestFieldKey":"contact_postcode","templateFieldKey":"postal_code"}]}
  ],
  "candidateAssemblies": [{
    "selections": [
      {"secretId":"30000000-0000-4000-8000-000000000001","expectedRevision":"iris-profile-1","groupRef":"traveler-profile","requestedFields":[{"fieldId":"40000000-0000-4000-8000-000000000001","fieldKey":"title"}]},
      {"secretId":"30000000-0000-4000-8000-000000000002","expectedRevision":"iris-passport-1","groupRef":"traveler-passport","requestedFields":[{"fieldId":"40000000-0000-4000-8000-000000000002","fieldKey":"passport_number"}]},
      {"secretId":"30000000-0000-4000-8000-000000000003","expectedRevision":"me-profile-1","groupRef":"contact","requestedFields":[{"fieldId":"40000000-0000-4000-8000-000000000003","fieldKey":"phone"}]}
    ],
    "entityBindings": [
      {"groupRef":"traveler-profile","entityId":"20000000-0000-4000-8000-000000000002"},
      {"groupRef":"traveler-passport","entityId":"20000000-0000-4000-8000-000000000002"},
      {"groupRef":"contact","entityId":"20000000-0000-4000-8000-000000000001"}
    ],
    "targetBindings": [
      {"targetRef":"traveler_title","secretId":"30000000-0000-4000-8000-000000000001","fieldId":"40000000-0000-4000-8000-000000000001","groupRef":"traveler-profile"},
      {"targetRef":"passport_number","secretId":"30000000-0000-4000-8000-000000000002","fieldId":"40000000-0000-4000-8000-000000000002","groupRef":"traveler-passport"},
      {"targetRef":"contact_phone","secretId":"30000000-0000-4000-8000-000000000003","fieldId":"40000000-0000-4000-8000-000000000003","groupRef":"contact"}
    ]
  }]
}
```

Making these items only Save targets with an empty assembly would recollect
usable fields. Keep the selections while collecting the two missing fields.

### Mapping corrections and phone controls

For `memory_collection_mapping_invalid`, inspect the returned `diagnostic`
against the current templates. Locations are zero-based: `groupIndex` selects
`collectionGroups`, `mappingIndex` selects that group's `fields`, and
`fieldIndex` selects the top-level requested `fields`. Use distinct groups for
passenger and booking-contact roles, retaining the same intended entity and
suitable saved selections. Each group uses one template; its field keys must
come from that template.

When validation rejected a new mapping before any request was created, correct
the identified mapping and resolve again with the same session/clientRequestId.
Recheck the complete mapping before retrying; waiting or resending unchanged
input cannot repair it. Continue through the returned consent/collection or
`ready` result. If a request or approved batch already exists, preserve its
original fingerprint and follow its owning continuation instead. Report a
remaining blocker only after a supported correction cannot resolve it; a
mapping error alone is not a reason to abandon the selected checkout.

For one booking contact, use `contactProfile` with the exact person and one
`profileField` per logical field. Use explicit `collectionGroups` and
`candidateAssemblies` for other forms. Each call uses one mapping style.

Request one canonical phone field. After release, use `phoneParts` (fullPhone,
countryCode, phone, optional country) to match the current rendered controls.
For example, enter digits in a numeric calling-code input and use the exact
option value for a country select. The agent may adapt the presentation while
preserving the underlying fact. Telephone country and residence country are
separate requirements. `phoneTargets` remains available for verified
projections. If a target returns `mappingRequired`, use the logical phone and
re-observe the merchant controls. If the remaining ambiguity is the control,
hand over that field in the same browser. Ask only for a genuinely missing fact.
A calling code such as +1 does not establish country. Keep the same release
when correcting presentation or filling a re-rendered field.

## Present and continue the request

Show each saved secret name, its intended person and only requested field labels.
Separate reused fields from missing inputs: “Iris: Passport number saved;
passport expiry needed” is useful; listing Passport twice without fields is not.
Use value-free labels and the existing request view/control. Do not add another
question beside an already visible request.

| Result or decision | Next action |
| --- | --- |
| `ready` | Map and fill the complete authorized batch; optional collected extras are not task output. |
| `kind: request_required` | Present the secure request once. After a recorded decision, resume a form using `resolve_browser_form_values` with only `taskId` and `resumeRequestId`. |
| Saved candidate conflict | Use the returned chooser once. The user selects an exact stored option. Then replay the original resolver and key. Honor the separate field-release decision. |
| Declared Provide different details | The user can select the stored alternative through the chooser, then the original resolver switches to fresh collection with the same inputs. An account change that obsoletes a saved sign-in prompt uses the request withdrawal path in [Requests](requests-and-email.md). |
| `saveOutcome.status: saved` | Confirm the returned item/field labels without values. |
| `saveOutcome.status: not_saved` | Current-run use only. Use once creates no Secrets records. |
| Failed or unknown Save | Inspect the same request; keep its draft/identity. Do not claim Saved, create a second save, or silently substitute Use once. |

Approval and collection can be separate service-issued stages of the same form.
Keep one active decision per stage; a status question does not create another.
Read the recorded decision before continuing. The form resolver uses its stored
mapping and shares one transient retry with the agent. If an older request
reports that stored replay is unavailable, use the original form arguments and
clientRequestId if available. Standalone `materialize_secrets` still replays its
original input. If the service is temporarily unavailable after recovery, retain
the offer and report the task as paused. A definitive pre-submission blocker
with no pending action follows the host's booking failure path. A saved optional
extra is usable only if included in the ready batch. Collect only newly needed
fields through the applicable policy.

## Website login correction

Website login email is independent of Personal profile email. Missing login
identity belongs to typed `login.website` collection, not a saved profile
selection. The authenticated form may prefill an editable same-entity profile
email; this suggestion never authorizes a login or changes the profile.

After the merchant rejects a login, rediscover that exact site's owned Website
login and current revision/field IDs. Use `request_secret_values` in the SAME
task with a fresh correction `idempotencyKey`, `secretId`,
`expectedContentRevision`, and only the email/username/password fields needing
correction (`fieldRef`, human label, appropriate `inputType`). Set `context.url`
to the actual login destination and describe the correction in `context.purpose`.
The secure form offers updating that existing login; never ask for credentials
in chat, create a duplicate account/login, or substitute a profile email.
A missing password alone does not require changing the saved identifier.

Present the returned secure Mini App link once and wait for that exact request.
After Save, confirm the update, rediscover the new revision, and resolve/release
its exact fields under current consent before filling the freshly observed
merchant form. Preserve omitted fields, the same task, browser and cart; verify
sign-in before continuing. Cancel/denial does not update credentials or permit
another release. On another explicit rejection, do not reuse that rejected
revision: request the next supported correction, without looping attempts.

A service-issued **Provide different details** choice on a still-pending batch
keeps its original resolver/body/key and exact decision, as above. Do not replace
that continuation with a generic request. Use once changes no saved secret.
Reviewed Save on a compatible partial target updates only supplied fields;
Save after Provide different details creates a new secret and preserves the
rejected one. This differs from explicit Website login correction above, which
updates the existing revision-bound login. A new correction after a fulfilled
login attempt is a distinct intent/key; retry that same correction unchanged.
A request-slot or revision conflict requires reading/reconciling the existing
request, not opening parallel forms or restarting the purchase.

## Manage existing Secret records

Use one requested site or all-sites scope with the applicable status filter.
Use `list_secrets` or `get_secret` for silent metadata reads and
`show_secrets` for an explicit view. Use the exact item and current revision
for `update_secret` or `delete_secret`, which archives editable records.
Restore through `update_secret` with `status: "active"` only when requested.
If the revision changed, read the same record and reevaluate the change.

For purchasing research, use `get_secret_profile_context` for the intended
person before asking for age. Supply the date of the stay or departure.
The consent-required status means a source exists; use its supported consent path when
the task needs it. Distinguish that from missing, ambiguous, or unavailable
data. Use the calculated age for the task and leave the underlying birth
date private.

## Explicit Save and updates

For an explicit request to save or update supplied ordinary or protected values,
call `save_secret` directly, preserving the user’s values and any supplied
description. Supplying checkout details alone is not a request to save them. Save the
requested partial item without blocking on optional fields or a description.
An explicit “do not save” takes precedence over inferred reuse or a default;
use authorized details only for this task. Select the
person/organization from context or create the appropriate new entity; use Me
for self or unusable identity hints. Direct Save uses `newEntity.name`; the
form collection contract uses `collectionGroups.newEntity.displayName`. Do not
interchange these fields. Use Personal profile or Organization
profile for default profile titles and retain custom titles. Do not invent
placeholder values, require a collection session or ask for the same values
again. Retry the same client request identity and unchanged input after an
ambiguous result; a new key is for a genuinely distinct Save intent. Payment
and Save have independent outcomes: if the purchase succeeded but Save is
unconfirmed, recover only the same Save with unchanged input/key. Keep the
completed purchase and report Save separately; never purchase again to save details.

For updates, omitted fields preserve values; `null` clears a named field and
strings stay byte-exact. Never read a stored secret merely to preserve it.
Confirm persistence from the returned receipt. For an updated existing secret,
check value-free `get_secret` availability: an archived secret stays archived
until an explicit restore. A failed availability read does not undo a successful
Save. For missing standalone Save input, use the existing secure Secrets editor
rather than a placeholder, task collection or clipboard detour.

Clipboard input exposes plaintext: require a field-specific choice and allow
direct input. Never fetch clipboard contents speculatively. If direct Save
is unavailable, report the blocked save; preserve installation and sign-in.
For updates/deletions, identify the exact owned secret and expected revision
through the current metadata APIs. `correct_secret_field` follows its own
service-issued correction decision; do not invent a different-details choice.

Use authorized values through the host's documented targeted input only for
the intended form/task. Public recipient fields may also be used for the
exact requested transfer. For explicitly requested protected recall, show a
value only when the approved purpose explicitly authorizes revealing it in
this chat; form-use consent does not grant that permission. Otherwise do not
expose values in chat, files, logs, unrelated
forms, screenshots exported to others or external messages. A complete batch
must resume its same request/resolver after the recorded decision, including
when another channel supplied the winning answer. On denial, do not release
the denied values; continue only the parts that remain authorized.

An expired fulfilled release is not a denial. Refresh the footprint, verify
the same active form and resolve again with a new clientRequestId as the
service directs. Current policy decides whether another review is needed.
Preserve the task, merchant and payment operation; do not recollect every
field, replay an expired artifact or use a new identity to bypass a denial.
