Type: ProjectM.Tiles.TileBoundsHelpers:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetMergedBounds:
		Accessibility: Public
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x04BBD720
		Ram Offset 0x184bbe320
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
		File Offset 0x04BBD620
		Ram Offset 0x184bbe220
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
		File Offset 0x04BBD760
		Ram Offset 0x184bbe360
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