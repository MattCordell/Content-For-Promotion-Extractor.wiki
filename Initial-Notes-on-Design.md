# Welcome to the Content-For-Promotion-Extractor wiki!
Initial Considerations:
## Requirement to extract any variety of core components, in priority
1. Concepts - All extension components related to a specific concept.
2. Descriptions - Synonym improvements from an extensions, for existing concepts.
3. Relationships - Improved concept definitions from extensions, for existing concepts.

Process will likely be:



	Process relationships first and identify any dependencies (find dependencies, and add them too)
	"select from rels where sourceId in (extractList) and destinationId.module not in (modules available)
	extract from concepts, rels and description

Input Arguments:
1. Type of components Concepts|Descriptions|Relationships
2. List of desired components for extraction
3. TargetSnapshot
4. Primary module
5. Secondary module

Argument 1 might be unnecessary, as could be inferred from input list using partitionID. However, makes things clearer and can leveraged for validation.