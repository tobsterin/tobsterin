<div align="center">

<a href="https://github.com/tobsterin/Multi-Region-EHR-API">
  <img src="./assets/federated-identity.svg" width="100%"
       alt="Three patient records for the same person — in the UK, Germany and France — resolving to a single pseudonymised identity in a global master patient index, while every clinical record stays in its own region" />
</a>

**Cloud and healthcare data infrastructure.**<br/>
I build systems where patient records cross borders and patient data doesn't.

</div>

---

## Featured work

### [Multi-Region EHR API](https://github.com/tobsterin/Multi-Region-EHR-API)

A cross-border health record prototype for the UK, Germany and France. Clinical data never
leaves the region it was created in — only salted hashes and UUIDs are allowed across a
border. With the pseudonymisation salt in place, one `terraform apply` stands up all three
regions — every table, Lambda, layer and API.

<table>
<tr>
<td width="33%" valign="top">

**Residency by construction**

Regional DynamoDB tables per country for patient and clinical resources. The global table
holds pseudonymised pointers only — hashes and UUIDs, never a record.

</td>
<td width="33%" valign="top">

**Identity without disclosure**

A DynamoDB stream triggers a registrar that salted-SHA-256s national IDs and matches them
in the index. Three countries agree on one person without any of them learning another's
identifier — and the links compose.

</td>
<td width="33%" valign="top">

**Fail-closed access**

Cognito JWT authorizer on every route, RBAC by group. Clinicians read patient data;
auditors authenticate successfully and are still refused it, by design.

</td>
</tr>
</table>

The part worth seeing — the same person, asked for from any of the three:

```console
$ mpi GET "/mpi?national_id=<UK national ID>"      # asked from France
[{"region": "uk", "patient_uuid": "7956c0ad-a8b6-44d6-add2-940f4f90c745"}]

$ mpi GET "/mpi?national_id=<FR national ID>"      # asked from the UK
[{"region": "fr", "patient_uuid": "7956c0ad-a8b6-44d6-add2-940f4f90c745"}]
```

Same UUID from every direction, and nothing but a hash and a UUID ever crossed a border.
The French record is the interesting one: it never mentions Britain at all. It discloses
only the German identifier — and still resolves to the same person, because Germany had
already linked itself to the UK. The links compose.

### Reading across a border

<a href="https://github.com/tobsterin/Multi-Region-EHR-API#4-data-flow-clinic-visit">
  <img src="./assets/federated-read.svg" width="100%"
       alt="The federated read path: a clinician in France resolves a patient UUID in the global MPI, exchanges it for a local patient id in the UK regional mapping table, fetches the clinical record from the UK region, and holds it in memory only" />
</a>

Agreeing on an identity is only half of it. A regional clinical table is keyed on that
region's own `patient_id`, so a global UUID cannot fetch a record by itself. Each region
keeps a `mapping_table_<region>` — `patient_uuid → patient_id` — written by the registrar
the moment a record is inserted. A foreign lookup resolves the UUID globally, exchanges it
for a local ID *inside the region that issued it*, and reads the record there. The local
patient ID never leaves its own region, and the requesting region persists nothing.

The tables are deployed and populated across all three regions; the read path that consumes
them is the next milestone.

**[→ Full walkthrough, architecture and threat model](https://github.com/tobsterin/Multi-Region-EHR-API#36-walkthrough-cross-border-identity-linking)**

---

<div align="center">
<sub>

Terraform · AWS Lambda · DynamoDB global tables · API Gateway · Cognito · Python · FHIR R4

</sub>
</div>
