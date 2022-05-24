Type: ProjectM.CastleBuilding.Placement.GetPlacementResourcesResult:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetResult:
		Accessibility: Public
		Return Type: ProjectM.CastleBuilding.Placement.PlacementResourcesResult
		File Offset 0x01998EB0
		Ram Offset 0x181999ab0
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
		File Offset 0x01998CD0
		Ram Offset 0x1819998d0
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
		File Offset 0x01998A60
		Ram Offset 0x181999660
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
		File Offset 0x01998BB0
		Ram Offset 0x1819997b0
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
		File Offset 0x019987C0
		Ram Offset 0x1819993c0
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
		File Offset 0x01999360
		Ram Offset 0x181999f60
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