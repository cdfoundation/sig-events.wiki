The following discussions are unresolved

- [#22](https://github.com/cdfoundation/sig-events/discussions/22) What encapsulates something runnable in a CD pipeline?
  - Plenty of comments, but unclear what would be needed to resolve this
  - [ ] Erik to look into the discussion and try to summarize it
- [#24](https://github.com/cdfoundation/sig-events/discussions/24) What is an Artifact?
  - Artifacts vs. compositions vs. components, software vs. hardware.
  - Discussed on 2 Nov, see [#24](https://github.com/cdfoundation/sig-events/discussions/24)
- [#26](https://github.com/cdfoundation/sig-events/discussions/26) Security events
  - No comments from anyone 
- [#28](https://github.com/cdfoundation/sig-events/discussions/28) Continuous Deployment Events
  - What is an environment?
  - Should services and environments have starting and completed events?
  - Do deployments events have sub-events?
- [#30](https://github.com/cdfoundation/sig-events/discussions/30) GitOps Version Control Events
- [#35](https://github.com/cdfoundation/sig-events/discussions/35) [C.Deliv] Product Compositions
- [#37](https://github.com/cdfoundation/sig-events/discussions/37) [C.Deliv] Confidence Labels
- [#38](https://github.com/cdfoundation/sig-events/discussions/38) [C.Deliv] Environment allocation
- [#40](https://github.com/cdfoundation/sig-events/discussions/40) How to take decisions in Vocabulary Work-group
  - Where to document how we take decisions?
- [#49](https://github.com/cdfoundation/sig-events/discussions/49) Continuous operation bucket / Incident events
- [#50](https://github.com/cdfoundation/sig-events/discussions/50) Contributions and benefits from SPDX
- [#56](https://github.com/cdfoundation/sig-events/discussions/56) CloudEvents for container image registry updates?
  - Good discussion, what actions should be taken from it?
- [#60](https://github.com/cdfoundation/sig-events/discussions/60) What is the correct/best way to create a Cloudevents extension?
  - Attributes as top-level attributes vs. under the `data` attribute
  - Also discussed several times in the Vocabulary work group
- [#68](https://github.com/cdfoundation/sig-events/discussions/68) Experimental buckets to allow prototyping
- [#89](https://github.com/cdfoundation/sig-events/discussions/89) Interoperable events (on the example of CD Events and Keptn)
  - More of an announcement than a discussion, but should have some feedback from someone
- [#90](https://github.com/cdfoundation/sig-events/discussions/90) Casing/delimiter style for attributes in events
- [#103](https://github.com/cdfoundation/sig-events/discussions/103) How can we generate code for our events?

The following actions are ongoing or planned.

Open:

- [7 September](https://hackmd.io/2FRGlw9fTMmKN1OQUVvguA#Meeting-7th-September)
  - [ ] Mattias: It would be good to draw a picture that represents our protocol stack
- [27 July](https://hackmd.io/2FRGlw9fTMmKN1OQUVvguA#Meeting-27th-Jul)
  - [ ] Andrea: Andrea to add more context about zipkin to https://github.com/cdfoundation/sig-events/pull/86
- [13 July](https://hackmd.io/2FRGlw9fTMmKN1OQUVvguA#Meeting-13th-July)
  - [ ] Andrea: Andrea to reach out to Spinnaker folks
  - [ ] Alois: Alois to connect with OTLP experience engineers @ Dynatrace
- [20 April](https://hackmd.io/2FRGlw9fTMmKN1OQUVvguA#Meeting-April-20)
  - [ ] Tracy: Bring GitOps events up with GitOps working group in CNCF
  - [ ] Tracy: Request people from GitLab and GitHub to join the vocabulary workgroup
  - [ ] Alois: On next Vocab WG meeting, resent ideas to merge [Keptn spec](https://github.com/keptn/spec) with CD Events spec
  - [ ] Andrea: Add some thoughts to the Change discussion
  - [ ] Erik: Start a GitHub discussion on how to introduce what an event-based system would look like and what the benefits are.
  - [ ] Tracy: Request people from Jenkins to join the vocabulary workgroup
- [23 March](https://hackmd.io/2FRGlw9fTMmKN1OQUVvguA#Meeting-March-23rd)
  - [ ] (Tracy) Continuous Tests as its own bucket
  - [ ] (Alois) Deployments and versions (e.g. blue/green)
  - [ ] (Mauricio) Core / base / orchestration events - [Pull Request?](https://github.com/cdfoundation/sig-events/pull/31)
  - [ ] (Alois) Status changed / heartbeat events
  - [ ] (Steve) Add deployment start/finish events


Old/Closed

- [#15](https://github.com/cdfoundation/sig-events/discussions/15) Generic vs. concrete activity events?
  - Plenty of comments, seemingly all in favor of having a set of generic activity events
  - Do we also have concrete activity events? (build, test etc.)
  - [Discussed 5 Oct](https://hackmd.io/2FRGlw9fTMmKN1OQUVvguA#Meeting-5th-October)
  - [Resolved 2 Nov](https://hackmd.io/2FRGlw9fTMmKN1OQUVvguA#Meeting-2nd-November) (See discussion [#15](https://github.com/cdfoundation/sig-events/discussions/15))
- [x] Erik: Start a discussion on aligning around a format for keys/attributes under data [#90](https://github.com/cdfoundation/sig-events/discussions/90)
- [x] Mattias to create GitHub Issues to track missing docs and code duplication in the SDK [#94](https://github.com/cdfoundation/sig-events/issues/94), [#95](https://github.com/cdfoundation/sig-events/issues/95)
- [x] Erik: Erik to make the current wiki up-to-date before the next SIG
- [x] Andrea: Create PR for removing bucket names from event types (solved by Mauricio)
- [x] Mattias: Start a GitHub discussion on Incident events [Discussion #49](https://github.com/cdfoundation/sig-events/discussions/49)
- [x] Erik: Start a GitHub discussion on what to aim for us being able to present at CDCon [#48](https://github.com/cdfoundation/sig-events/discussions/48)
- [x] Erik: Dig up Jenkins Summer-of-Code Events plugin contacts and see if they are interested in being involved
- [x] (Andrea) Buckets (or phases) of events [Discussion](https://github.com/cdfoundation/sig-events/discussions/44)
- [x] (Tracy) GitOps specific events - [Discussion](https://github.com/cdfoundation/sig-events/discussions/30)
- [x] (Mattias) 4keys specific events / mappings - [Discussion](https://github.com/cdfoundation/sig-events/discussions/42)
- [x] (Erik) What is a "change", granularity of events (PR, commit) - [Discussion](https://github.com/cdfoundation/sig-events/discussions/34)
- [x] (Steve) DevSecOps specific events and bucket - [Discussion](https://github.com/cdfoundation/sig-events/discussions/26)
- [x] (Steve) Environments - [Discussion](https://github.com/cdfoundation/sig-events/discussions/28)
- [x] (Andrea) Lightweigth vs. heavyweigth events (artifacts, logs) - [Discussion](https://github.com/cdfoundation/sig-events/discussions/47)
- [x] (Erik) New [CD Bucket events](https://github.com/cdfoundation/sig-events/pull/23)
  - [Artifact / Component discussion](https://github.com/cdfoundation/sig-events/discussions/24)
  - [Product Compositions discussion](https://github.com/cdfoundation/sig-events/discussions/35)
  - [Confidence Labels discussion](https://github.com/cdfoundation/sig-events/discussions/37)
  - [Environment Allocation discussion](https://github.com/cdfoundation/sig-events/discussions/38)
- [x] (Mauricio) PR to link bucket docs to introduction doc - [Pull Request](https://github.com/cdfoundation/sig-events/pull/32)
- [x] (Andrea) Create issue about removing the bucket from the event type - [Issue](https://github.com/cdfoundation/sig-events/issues/45)