Datastructure (Software-Code) ("BrainSimIII\UKS\Thing.cs"). Represents a [[ConceptGraphNode]]. 

Contains:
  - List `relType`
  - List `source`
  - List `target`
  - Number `weight`
    - For calculations for signal-flow in the [[SoftwareUKS]].

The three lists work in Interplay with the [[SoftwareUKSRelationship]]-Object. A link to the relationship-object is filled in one of the three lists depending on the role in the relationship. The relationship-object then has three variables with the parts of the relationship filled in. // So that the relationship can be displayed nomatter from what "thing" you access it.

Concrete things are saved in the UKS XML-file.