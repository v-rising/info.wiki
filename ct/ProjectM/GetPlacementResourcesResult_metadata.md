Type: ProjectM.CastleBuilding.Placement.GetPlacementResourcesResult:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetResult:
		Accessibility: Public
		Return Type: ProjectM.CastleBuilding.Placement.PlacementResourcesResult
		File Offset 0x0353E080
		Ram Offset 0x18353f280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 2:
			Name: placementResult
			Type: ProjectM.CastleBuilding.Placement.PlacementResult
			Default Value: 
		Parameter 3:
			Name: serverTime
			Type: System.Double
			Default Value: 
	Method: GetResourceRequirements:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0353DEA0
		Ram Offset 0x18353f0a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 3:
			Name: result
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, System.Int32>
			Default Value: 
	Method: AddResourceRequirements:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0353DC30
		Ram Offset 0x18353ee30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: result
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, System.Int32>
			Default Value: 
	Method: GetDismantleResources:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0353DD80
		Ram Offset 0x18353ef80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 2:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: result
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, System.Int32>
			Default Value: 
		Parameter 4:
			Name: serverTime
			Type: System.Double
			Default Value: 
		Parameter 5:
			Name: entityToDestroy
			Type: Unity.Entities.Entity
			Default Value: 
	Method: AddDismantleResult:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0353D990
		Ram Offset 0x18353eb90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: blueprintData
			Type: ProjectM.BlueprintData
			Default Value: 
		Parameter 2:
			Name: result
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, System.Int32>
			Default Value: 
		Parameter 3:
			Name: serverTime
			Type: System.Double
			Default Value: 
		Parameter 4:
			Name: entityToDestroy
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasEnoughResources:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0353E530
		Ram Offset 0x18353f730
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
			Name: serverDebugSettings
			Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
			Default Value: 
		Parameter 3:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 