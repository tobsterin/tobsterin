<div align="center">

<a href="https://github.com/tobsterin/Multi-Region-EHR-API">
  <img src="./assets/federated-identity.svg" width="100%"
       alt="Three patient records for the same person — in the UK, Germany and France — resolving to a single pseudonymised identity in a global master patient index, while every clinical record stays in its own region" />
</a>

### Federated healthcare data across borders.

<sub>FHIR-aligned · designed for GDPR data residency</sub>

</div>

---

## [Multi-Region EHR API](https://github.com/tobsterin/Multi-Region-EHR-API)

**One person. Three countries. Three patient records. One identity.**

```console
# asked from France
$ mpi GET "/mpi?national_id=<UK national ID>"
[{"region": "uk", "patient_uuid": "7956c0ad-a8b6-44d6-add2-940f4f90c745"}]

# asked from the UK
$ mpi GET "/mpi?national_id=<FR national ID>"
[{"region": "fr", "patient_uuid": "7956c0ad-a8b6-44d6-add2-940f4f90c745"}]
```

The identity resolves globally. The patient records don't.

### Reading across a border

<a href="https://github.com/tobsterin/Multi-Region-EHR-API#planned-read-path">
  <img src="./assets/federated-read.svg" width="100%"
       alt="The federated read path: a clinician in France resolves a patient UUID in the global MPI, exchanges it for a local patient id in the UK regional mapping table, fetches the clinical record from the UK region, and holds it in memory only" />
</a>

UUIDs cross regions. Local patient IDs don't. Clinical records stay put.

**Tables deployed — federated read path next.**

**[→ Explore the architecture](https://github.com/tobsterin/Multi-Region-EHR-API#1-core-architecture)**

**[→ A patient's journey across borders](https://github.com/tobsterin/Multi-Region-EHR-API#5-follow-a-patient-across-borders)**

**[→ Read the threat model](https://github.com/tobsterin/Multi-Region-EHR-API#9-operations--threat-model)**

---

<div align="center">
<sub>

**Under the hood**

Terraform · AWS Lambda · DynamoDB Global Tables · API Gateway · Cognito · Python · FHIR R4 · SNOMED CT

</sub>
</div>
