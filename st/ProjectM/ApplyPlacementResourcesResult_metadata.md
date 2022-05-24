Type: ProjectM.CastleBuilding.Placement.ApplyPlacementResourcesResult:
	Base Class: 
		System.Object

	Interfaces:

	Method: Execute:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049348C0
		Ram Offset 0x1849354c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: resourcesResult
			Type: ProjectM.CastleBuilding.Placement.PlacementResourcesResult
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 3:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
	Method: RemoveItemsDueToResourceRequirements:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04934960
		Ram Offset 0x184935560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: ProjectM.CastleBuilding.Placement.PlacementResourcesResult
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
	Method: AddItemsFromDismantleResources:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04934720
		Ram Offset 0x184935320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: ProjectM.CastleBuilding.Placement.PlacementResourcesResult
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 3:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 