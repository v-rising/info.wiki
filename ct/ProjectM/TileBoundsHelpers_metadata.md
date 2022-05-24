Type: ProjectM.Tiles.TileBoundsHelpers:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetMergedBounds:
		Accessibility: Public
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x02C2A780
		Ram Offset 0x182c2b980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetMergedBounds:
		Accessibility: Public
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x02C2A680
		Ram Offset 0x182c2b880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entities
			Type: Unity.Collections.NativeArray`1<Unity.Entities.Entity>
			Default Value: 
	Method: TryGetCombinedNestedBounds:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02C2A7C0
		Ram Offset 0x182c2b9c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: parentEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: bounds
			Type: ProjectM.BoundsMinMax
			Default Value: 