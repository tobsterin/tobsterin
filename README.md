## About me

I’m Sam, a residential architect in London moving into digital business analysis and systems design. I run Retro Design House, where I often start a brief by asking a family to walk me through an ordinary day at home. That’s usually when I find out what they’ve left out of the brief.

At STArchitects we kept redrawing similar kitchens and bathrooms for different flats. I built AutoCAD blocks so we could switch layouts from a dropdown. My manager was sceptical until I showed him on a drawing he knew. Then he started showing other people.

I’m interested in working with users and engineers to decide how software should behave, especially when information is sensitive or incomplete. I hold the AWS Certified Solutions Architect – Associate certification.

## [Multi-Region EHR API](https://github.com/tobsterin/Multi-Region-EHR-API)

**If a patient moves abroad, how can a clinician find out where their records are held?**

I built an independent AWS prototype to explore that question. A shared index links a patient’s identifiers across the UK, Germany and France. Each region keeps its own clinical records.

[![Three regional records linked by one shared patient identity, with clinical data stored separately in each region.](./assets/federated-identity.svg)](https://github.com/tobsterin/Multi-Region-EHR-API#1-core-architecture)

### What works today

In this example the French record refers to a German identifier, and the German record refers to a UK identifier. The two lookups return the same patient UUID. Neither response contains clinical notes.

```console
$ mpi GET "/mpi?national_id=<UK national ID>" "$CLIN"
[{"region": "uk", "patient_uuid": "7956c0ad-a8b6-44d6-add2-940f4f90c745"}]

$ mpi GET "/mpi?national_id=<FR national ID>" "$CLIN"
[{"region": "fr", "patient_uuid": "7956c0ad-a8b6-44d6-add2-940f4f90c745"}]
```

The order of registration matters. If the record being referenced hasn’t been registered yet, the link can be missed. The [patient walkthrough](https://github.com/tobsterin/Multi-Region-EHR-API#5-follow-a-patient-across-borders) shows how that can happen.

### What I’m designing next

**If one region can’t respond, how do we stop a partial history looking complete?**

I’ve written user stories and test cases for a proposed GP summary. One covers the warning a clinician should see when a region is unavailable. Another links each summary line to its source encounter. GP review and implementation are still ahead.

The diagram below shows a proposed way to request clinical records across borders. Each region would need to authorise access before returning any clinical information.

[![Proposed clinical read path from a regional record through the identity index to separate regional requests.](./assets/federated-read.svg)](https://github.com/tobsterin/Multi-Region-EHR-API#planned-read-path-for-individual-clinical-records)

[Architecture](https://github.com/tobsterin/Multi-Region-EHR-API#1-core-architecture) · [Patient walkthrough](https://github.com/tobsterin/Multi-Region-EHR-API#5-follow-a-patient-across-borders) · [Threat model](https://github.com/tobsterin/Multi-Region-EHR-API#9-operations--threat-model)

**Tools** · Python · Terraform · AWS Lambda · API Gateway · DynamoDB · Cognito · FHIR R4
