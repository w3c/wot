# WoT TD Calls

https://www.w3.org/WoT/IG/wiki/WG_WoT_Thing_Description_WebConf

## Slot 1 - 02 December 2026

### Meeting Information

**Attendees:**
* Ege Korkan
* Kunihiko Toumura
* Sebastian Käbisch
* Ben Francis
* Cristiano Aguzzi
* Kazuyuki Ashimura
* Christian Glomb
* Mahda Noura
* Tomoaki Mizushima
* Daniel Peintner
* Michael Koster

**Scribe:** Cristiano Aguzzi

**Regrets:** None

#### Agenda for Today

**Ege:** Today we are going to review Modbus binding and the `@type` in forms.

**Kazuyuki:** During the main call, we wanted to talk with you about several topics coming from TPAC.

**Ege:** Sure, we can put them on the agenda for next time.

**Kazuyuki:** can send an email separately about that to you.

**Ege:** ok.

#### Minutes
-> https://github.com/w3c/wot/pull/1355 PR 1355

**Ege:** Last week we only had the Thursday session; we mainly discussed the new toolchain.

**Ege:** Any remarks?

(none; approved)

#### `@type` Forms
-> https://hackmd.io/wZ1ODfvPSOiz4mcu5pTDWg New Forms Design with `@type`

**Ege:** The proposal is coming from a long discussion spanning from different issues and PRs.

*(Ege shows a design document about forms)*

**Ege:** Current problems: the protocol resource concept does not fit in the URI syntax. Sometimes you need to escape characters.

**Cristiano:** For the record, I don't see it as a big problem.

**Ege:** Also, IANA schemes don't always describe the resource -> for example MQTT scheme is describing the broker.

**Ege:** Another problem is that URI schemes don't always match the underlying protocol, and it is not enough to select the right protocol. That's why we introduced the "subprotocol" keyword.

**Ege:** Finally, we don't have a means to identify the version of the binding.

**Ege:** Any comments?

**Kazuyuki:** All the problems identified are real pain points. But probably, we should categorize them.

**Cristiano:** I recognize that the other problems mentioned are actually a hint that our model is not working well.

**Daniel:** When you have to pass structured information, there is no easy way to serialize it.

**Sebastian:** The biggest disadvantage is that it is hard to explain how to use the href. It took some time to explain to people.

*(Ege shows a TD example)*

**Ege:** The proposal is to extend each binding vocabulary as an extension of the form. Basically, use the `@type` field to communicate that the form is coming from a specific vocabulary.

**Ege:** One downside is that the form is more verbose (it gets another mandatory field).

*(Ege shows different examples of protocols)*

**Ege:** this mechanism enables binding versioning management.

**Ege:** with common definitions you get a better compacted TD.

**Sebastian:** nice approach to get rid of complicated definitions of href. It is definitely clearer. You can create a better 1:1 mapping with the concepts from the protocol. We are also getting more compliant with semantic JSON-LD. This is also in line with the current direction of the industry.

**Ege:** we can still do pure JSON processing.

**Cristiano:** I'm just afraid of letting people introduce specific library configuration into the TD. Also `@type` allows also arrays; what happens if I forget the `@type`, or use multiple form types?

**Ege:** all valid points that need to be addressed.

**Ben:** I wrote in detail in the issue. But I'm afraid that it goes against one of the most fundamental mechanisms in the Web. I strongly advocate keeping href, op, and eventually "subprotocol". I propose a compromise solution in the issue. I understand the need for this, but I prefer a compromise solution.

**Mahda:** I agree with Ben's comment regarding href. Semantics is getting more important. Href is an enabler of interesting use cases with Agents. Removing it would mean losing a fundamental part of WoT. More than one `@type` is dangerous. You need to put the version in the class instead of the whole ontology.

**Kazuyuki:** I tend to agree with people's concerns. Personally, I was wondering what we really want to do. Using `@type` is making TD more JSON-LD(ish). Is this approach valid? We can find some solution, but we should be careful if that is actually a fair use of `@type`.

*(Ege recommends following [issue 2250](https://github.com/w3c/wot-thing-description/issues/2250))*

#### Modbus Binding
-> https://github.com/w3c/wot-binding-templates/pull/508 PR 508 - Modbus Binding 1.0 Publication
-> https://deploy-preview-508--wot-binding-templates.netlify.app/bindings/protocols/modbus/diff.html Rendered diff
-> https://deploy-preview-508--wot-binding-templates.netlify.app/bindings/protocols/modbus/ Rendered HTML

**Sebastian:** I'm working on Modbus cleanup so that we will be ready to publish. Mahda helped a lot. I would ask to make her an editor.

**Cristiano:** Sure, happy to have her as an editor too.

**Sebastian:** I still think it was relevant to add the link to the original publication.

**Sebastian:** I added a new chapter about namespace and context. Ignore the values; we will fix them later.

*(Sebastian shows an example)*

**Sebastian:** We changed the way you declare the JSON-LD context.

**Daniel:** We also say that the preferred prefix is actually fixed.

**Sebastian:** Correct is fixed in the context file. The old style is more flexible.

**Cristiano:** Have you verified that this will work with the JSON schema?

**Sebastian:** I've updated it to keep in sync with the new approach, but I have to fully verify it.

**Sebastian:** There was no consistent usage of the types across the ontology, JSON schema, and SHACL. I fixed them with a pass of AI.

**Sebastian:** Then I updated the descriptions to refer to Modicon.

-> https://github.com/w3c/wot-resources/pull/37 PR 37 - init modbus resources

**Sebastian:** Finally, we need to settle on how to declare the context URLs of bindings, and their URL pattern.

**Ege:** +1.

**Ege:** Probably, this work is going to be only needed now and then later we can "copy and paste" this policy.

## Slot 2 - 03 December 2026

Cancelled
