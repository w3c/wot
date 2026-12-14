# WoT TD Calls

https://www.w3.org/WoT/IG/wiki/WG_WoT_Thing_Description_WebConf

## Slot 1 - 09 December 2026

### Meeting Information

**Attendees:**
* Michael Koster
* Robert Warren (left 30 mins earlier)
* Kunihiko Toumura
* Tomoaki Mizushima
* Christian Glomb
* Daniel Peintner

**Scribe:** Christian Glomb

**Regrets:** Ege Korkan

### Minutes
Minutes from last week's meetings approved.

### Discussion

#### Data Mapping
**Michael:** Where are we?

**Christian:** Open PR for data mapping -> open issue for JSON payload mapping.
https://github.com/w3c/wot-thing-description/pull/2247
Map core terms perspectively merged to TD, everything well-known and discussed during TPAC.
Would be great to get feedback on: `US2345-summary.md`.

**Michael:** Protocol binding terms should not be replaced?

**Christian:** Experts are the better ones to judge the binding-specific terms?

**Michael:** Shall protocol bindings be reviewed? And what about specific math operations like polynomial?

**Christian:** Might be, but no one is obliged.

#### JSON Payload Binding
**Michael:** JSON payload binding is next?

**Christian:** Yes, to exercise it.
https://github.com/w3c/wot-binding-templates/issues/512

**Christian:** Define "map" terms temporarily and then JSON payload binding based on it; update JSON payload binding afterwards.

**Christian:** Idea is to combine "map" and payload binding terms, e.g., first pick a value from a JSON structure and then apply "map" terms.

**Christian:** `US5-details.md` shows examples for JSON picking and writing.
TD examples are best for getting the idea.

**Michael:** "map" terms as a temporary extension like in other groups and to be processed in tools as a proposed extension (as in ASHRAE).

#### Binding Datatypes
https://github.com/w3c/wot-binding-templates/issues/488

**Daniel:** Checked and some types are not appropriate.
Bindings might have to be updated.

**Michael:** Find gaps between "web" and "protocol" data types.

**Michael:** Adjourn.

## Slot 2 - 10 December 2026

### Meeting Information

**Attendees:**
* Ege Korkan
* Robert Warren
* Kunihiko Toumura
* Tomoaki Mizushima
* Christian Glomb
* Daniel Peintner
* Mahda Noura
* Erich Barnstedt
* Michael Koster

**Scribe:** Ege Korkan

**Regrets:** None

### Minutes

#### TD PRs

##### PR 2248 Examples on URI Variables
https://github.com/w3c/wot-thing-description/pull/2248
Approved.

##### PR 2245 Security
https://github.com/w3c/wot-thing-description/pull/2245
Can happen, but very rare.

**Mahda:** should be fixed in the toolchain too.

**Ege:** approved.

#### Time Series

https://github.com/w3c/wot-thing-description/blob/main/planning/work-items/analysis/analysis-historical-data-work-item.md

**Ege:** Rob Warren can start some work on this, I think?

**Robert:** yes sure. I can also see some relation to the human binding topic.

#### Beckhoff ADS and Mitsubishi MCP

**Erich:** Beckhoff has made a review on ADS.

... Nothing from Mitsubishi yet.

**Tomoaki:** Matsuda-san is not from Mitsubishi Industries.

**Erich:** I might be able to reach someone too.

**Ege:** I will tag Kazuyuki.

**Ege:** We need to discuss interoperable profile.

**Ege:** we have to change the name probably, due to collision with Model Context Protocol.

**Erich:** how about MC?

**Ege:** ok let's do it.

**Ege:** (shows the feedback to Beckhoff and MCP)

#### Interoperable Profile

**Ege:** We will need to align on this new point.

**Erich:** better to remove now.
