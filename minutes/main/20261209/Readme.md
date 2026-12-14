# WoT Main Call Minutes 9 December 2026

## Attendees
Present:
1. Michael Koster
1. David Ezell
1. Kunihiko Toumura
1. Mahda Noura
1. Robert Warren
1. Tomoaki Mizushima
1. Daniel Peintner

Regrets:
1.  Kaz
1. Sebastian

Chair: Koster

Scribe: Koster

## Agenda:
https://www.w3.org/WoT/IG/wiki/Main_WoT_WebConf#9_December_2026

## Minutes

### Guests, New Members, and Invited Experts
mk: Kaz following up on IE applications

### Minutes from Dec. 2
-> https://github.com/w3c/wot/pull/1357 2 Dec. 2026

mk: any changes or corrections?<br>
...  approved

### Quick Items

mk: reviewed Nagasaki wiki

#### Property registry
rw: spoke with Dave R and<br>
... any document format, a table is required<br>
... low bar for document specification<br>
... RDF is OK, <br>
... ( presents a simple graph with the registry entry at the root )<br>
... QUDT example citing the QuantityKind - portable definitions<br>
... using other ontologies doesn't require W3C registration

mk: who are the audience and contributors?

rw: there is an unhappy area - wmo example<br>
... they know exactly what they want <br>
... how do we handle things like ambient room temperature of a thermostat<br>
... 80% of common cases which is too common (not domain specific)<br>
... things like air temperature, fluid temperature<br>
... not deep in application, more like the baseline

mk: is it mostly context, what it does, where it is...

rw: 4 items, thing, unit... and context - this is just for context<br>
... there will be domain specific vocabularies<br>
... we needed for a farm data set the humidity of a hops dryers<br>
... the hops people probably won't do this<br>
... also common context like cabinet/enclosure temperature for electronics

mk: that explains the scope better

de: can you explain the graph more, what is owl:unionOf?<br>
... Wanted to confirm that the registry entry root of the example graph is what is being created in the registry

rw: unionOf indicates that all definitions apply<br>
... (explains more of the graph)

de: these are all context

mk: had a power glitch, coming back now<br>
...  is the graph shape defined

rw: the registry only constrains the ontology alignment<br>
... SHACL could be used to constrain the entry shape, this is more to define an identifier and provide a text definition<br>
... immediately implementable by someone wanting to solve a simple problem - provides a ready-made identifier<br>
... makes the standard more accessible<br>
... another example is nominal voltage -

mk: how would the process work? would each entry be reviewed?

rw: using PRs and PR review to keep it simple<br>
... no new vocabulary

mk: where does this happen?

rw: SOSA and WoT<br>
... it could be a few dozen

mk: what's the role of the WoT group

rw: the WoT group is the governing body, also could be SOSA<br>
...  it would need to be added to our charter

mk: how much time and where would WoT discussion take place?

rw: the review should be less than one per month with PR run-through

mk: TD seems like the logical place but it won't take much time

rw: should be like MIME-types registry, not controversial

mk: captured what I wanted to cover<br>
... are there other questions/comments?

mk: Any other business for today?
... no more business, adjourned
