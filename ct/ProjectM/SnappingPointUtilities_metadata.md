Type: ProjectM.SnappingPointUtilities:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.SnappingPointUtilities/ClosestSnappingPoint

	Method: TryFindSnappingPoint:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01E263B0
		Ram Offset 0x181e275b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 2:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 3:
			Name: forBlueprintPrefab
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: mouseRay
			Type: ProjectM.Shared.Mathematics.Ray
			Default Value: 
		Parameter 5:
			Name: mouseWorldPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 6:
			Name: requireRaycastHit
			Type: System.Boolean
			Default Value: 
		Parameter 7:
			Name: rotationToMatch
			Type: System.Single
			Default Value: 
		Parameter 8:
			Name: targetEntities
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 9:
			Name: result
			Type: ProjectM.SnappingPointUtilities/ClosestSnappingPoint
			Default Value: 
	Method: FilterPointMatchingRotation:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01E25FE0
		Ram Offset 0x181e271e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: point
			Type: ProjectM.Tiles.SnappingPoint
			Default Value: 
		Parameter 2:
			Name: tileModel
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: userRotation
			Type: System.Single
			Default Value: 
	Method: IsInPointPrefabsSet:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01E26150
		Ram Offset 0x181e27350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: point
			Type: ProjectM.Tiles.SnappingPoint
			Default Value: 
		Parameter 3:
			Name: pointOwnerEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: prefabToPlaceOrMove
			Type: ProjectM.PrefabGUID
			Default Value: 