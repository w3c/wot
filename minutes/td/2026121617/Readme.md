# WoT TD Calls

https://www.w3.org/WoT/IG/wiki/WG_WoT_Thing_Description_WebConf

## Slot 1 - 16 December 2026

### Meeting Information

**Attendees:**
* Ege Korkan
* Sebastian Käbisch
* Daniel Peintner
* Kunihiko Toumura
* Christian Glomb
* Mahda Noura
* Michael Koster
* Robert Warren

**Scribe:** Daniel Peintner

**Regrets:** None

https://github.com/w3c/wot/pull/1359

**Ege:** Are there any remarks/feedback?

... none -> minutes approved.

### Toolchain

**Ege:** New features are dependent on the toolchain.

... guidance on using is not linked.

**Mahda:** Preliminary documentation so far.

... more to come.

**Ege:** PR 2255 is not deleting current stuff.

**Mahda:** Correct, everything is in the linkml directory, not removing anything.

... resources that are generated are not pushed (part of gitignore).

... added GitHub workflow.

... generated resources.

**Ege:** Graphviz still needed?

**Mahda:** Yes.

... LinkML figures are not that good.

... we use Graphviz for it.

**Ege:** Still need to do a full test.

**Mahda:** Open point for schemas/profiles/td_jsonschema.yaml.

... problem are the different levels of information.

... that's why we have this YAML file.

**Ege:** Still some fixes to be done?

... like type of `@type` becoming IRI instead of string.

**Mahda:** Not done yet.

... toolchain tests have divergence files.

... structured based on resources.

... where and why we diverged.

**Ege:** I think we should add them to this PR.

... btw, we don't get any rendering.

... how can we get a rendered version?

**Mahda:** Some files are copied over.

... everything is accessible via GitHub Pages.

... I can add links.

**Ege:** PR will be huge.

... will inform people that old stuff will be removed soon.

... real risk for implementations.

**Mahda:** Also w.r.t. repos like node-wot, Scripting API, discovery.

... people should try to validate it.

**Ege:** Scripting seems fine, uses resources folder.

... discovery seems to be okay as well.

**Daniel:** maybe we can ask AI who is pointing to those URIs.

**Ege:** I think GitHub can do that already (partly).

**Mahda:** This PR is solving a lot of the issues (~50 issues are solved).

... this is not mentioned in the PR.

**Ege:** Roundtripping and such.

**Mahda:** Yes.

... may I ask people to check whether those issues are really fixed?

**Ege:** We need to publish JSON-LD context.

**Mahda:** Yes, are on GitHub.io.

**Ege:** One more problem we have in wot-resources repo.

... we link github.io links.

**Mahda:** We can decide where it is put.

... BTW, ontology HTML pages are not done yet.

**Sebastian:** I noticed that GH artifacts have no version folder structure.

... wasn't there the idea of the timestamp?

**Ege:** Versioning information in static stuff.

... always unstable uses GitHub versions.

... we don't do that yet.

... bindings can always change.

... OPC UA does that also.

**Ege:** Please test if toolchain works for you.

... toolchain will not move.

**Mahda:** Correct, toolchain stays.

... there is also a command to check snippet validation.

... configuration will be optimized.

**Daniel:** Expected GH workflow checking validation.

**Mahda:** Yes, it is done.

... some things like TM are still experimental (pending open questions).

... needs some more work and testing.

**Ege:** w.r.t. open questions, maybe you can open issues.

**Robert:** I was asked to check RDF files.. Mahda can you point me to these files?

**Ege:** I mentioned you in the issue.

**Robert:** Thanks!

### JSON Binding

https://github.com/w3c/wot-binding-templates/issues/512

**Ege:** What is the expectation?

... JSON schema describing JSON data.

... we should say JSON schema is JSON payload.

... validation only taking care of this.

... maybe a problem with semicolon after contentType.

... do people expect more?

**Christian:** We can publish something without those mapping terms.

... TD 2.0 can have them while TD 1.1 can be linking them.

**Ege:** We miss the explanation of how the validation should be done.

... we don't mention it anywhere.

... node-wot (and other implementations) do it already.

**Christian:** Okay, I see.. I can drive that.

**Sebastian:** Wonder whether this topic relates to the subprotocol topic.

... assumption of structure.

**Ege:** Yes, that would be the next step.

### Modbus Binding

https://github.com/w3c/wot-resources/pull/37
https://github.com/w3c/wot-binding-templates/pull/508

**Sebastian:** 1 PR to publish Modbus binding.

... most open topics are done.

... currently I am testing.

... for example existing TDs.

... hope to finalize it in January.

... recently I changed how ontology files look like.

... got input from Manu Sporny.

https://github.com/w3c/wot-resources/issues/38

**Sebastian:** There is no one-fits-all solution.

... but Manu gave some advice.

... multiple versions get own version IRIs.

... latest version points to core namespace.

... this seems to be best practice.

... PR 508 uses core namespace `https://www.w3.org/ns/wot/binding/modbus#`.

... context has v1.

... JSON-LD has versions for development also.

... not sure if needed.

**Ege:** for TD that could be useful.

... for binding this is not the case since we don't get to REC.

**Sebastian:** What caused me a headache was that artifacts under a given version can change independently.

... based on the LinkML discussion we will add a `dateTime` and re-generate.

... disadvantage that a small change causes a full re-generation.

... README file will contain changelog.

... expect a rather stable Modbus document.

... Modbus is just an example with `dateTime` (e.g., `modbus/1.0/<datetime>/`).

... same for other bindings.

... I want to ask whether that makes sense for everybody.

**Sebastian:** Ontology versioning? Is that `dateTime`?

**Mahda:** Yes, can be. But I haven't seen `dateTime` in version IRI.

... can check that.

**Ege:** "1.0" is also a question for me.

... MQTT 3 and 5 ... how do we do that?

**Sebastian:** I think it is then the version of the document we are publishing.

**Ege:** Matter keeps evolving.

... industrial stuff is more stable.

**Sebastian:** I think it is for us internally.

... what if we remove "1.0". How can one know that we have a *new* version?

**Ege:** Not ideal, but people need to read the document.

**Sebastian:** Please take a look and provide comments. Modbus changes are done.

**Ege:** Maybe we can have a publication without fixing namespace yet.

... not sure.

... actual changes/content is good.

[adjourned]

## Slot 2 - 17 December 2026

### Meeting Information

**Attendees:**
* Ege Korkan
* Daniel Peintner
* Kunihiko Toumura
* Christian Glomb
* Tomoaki Mizushima
* Erich Barnstedt
* Mahda Noura

**Scribe:** Erich Barnstedt

**Regrets:** None

### Minutes

https://github.com/w3c/wot/pull/1359

**Ege:** Are there any remarks/feedback?

... none -> minutes approved.

## Toolchain Updates
**Ege:** To be merged, no further comments.

## ADS and Mitsubishi Bindings
**Ege:** Feedback from last week implemented and also *moved* 2 sections in OPC Classic and EtherNet/IP, Siemens and Beckhoff (ADS) bindings. Also removal of href in all bindings as discussed and a few small wording changes.

**Ege:** Additional Feedback: Read mentioned as additional option to ADS Observe Property as a default option - removed during the meeting.

**Ege:** Pull request merged. New link sent to Mitsubishi for review.

**Erich:** What bindings will we specify next?

**Ege:** Matter, ECHONET, Media over QUIC, Zenoh, DDS, KNX, OCPP!

**Ege:** Extend Modbus with RTU-specific extensions.

**Ege:** Namespace IRI discussion: https://github.com/w3c/wot-resources/issues/38

**Mahda:** Will fix and comment on toolchain issue (requires a Windows PC setup).
