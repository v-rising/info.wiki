Type: ProjectM.Tiles.TileHeightsConversionSystem:
	Base Class: 
		GameObjectConversionSystem

	Interfaces:

	Nested Types:
		ProjectM.Tiles.TileHeightsConversionSystem/SampledRaycastHit
		ProjectM.Tiles.TileHeightsConversionSystem/CalculateRelevantAabbs
		ProjectM.Tiles.TileHeightsConversionSystem/RelevantAABB
		ProjectM.Tiles.TileHeightsConversionSystem/BuildTargetTilesJob
		ProjectM.Tiles.TileHeightsConversionSystem/HeightPickingJob
		ProjectM.Tiles.TileHeightsConversionSystem/EntityData
		ProjectM.Tiles.TileHeightsConversionSystem/GroupHeightsJob

	Field: _SystemsBeforeCollision
		Type: System.Collections.Generic.HashSet`1<Unity.Entities.ComponentSystemBase>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: CalculatedGameplayHeights
		Type: System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,System.Collections.Generic.List`1<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.TileHeightData>>>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: CalculatedTerrainHeights
		Type: System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,System.Collections.Generic.List`1<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.TileHeightData>>>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _PrefabCollectionAuthoringQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C2DCA0
		Ram Offset 0x182c2eea0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02C2DD50
		Ram Offset 0x182c2ef50
		Virtual Method Slot: 13

	Method: ProcessAabbs:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x02C2E540
		Ram Offset 0x182c2f740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: relevantAabbs
			Type: Unity.Collections.NativeQueue`1<ProjectM.Tiles.TileHeightsConversionSystem/RelevantAABB>
			Default Value: 
		Parameter 1:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
		Parameter 2:
			Name: totalHalfTileBounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 3:
			Name: halfTilesToRaycast
			Type: Unity.Collections.NativeArray`1<System.Boolean>
			Default Value: 
		Parameter 4:
			Name: aabbs
			Type: Unity.Collections.NativeArray`1<ProjectM.Tiles.TileHeightsConversionSystem/RelevantAABB>
			Default Value: 
	Method: AabbToHalfTileBounds:
		Accessibility: Assembly
		Return Type: ProjectM.BoundsMinMax
		File Offset 0x02C2D130
		Ram Offset 0x182c2e330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: minAabb
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: maxAabb
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: CalculateHeights:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C2D480
		Ram Offset 0x182c2e680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameObjectLookup
			Type: ProjectM.GameObjectLookupConversionSystem
			Default Value: 
		Parameter 1:
			Name: dstEntityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 3:
			Name: halfTilesToRaycast
			Type: Unity.Collections.NativeArray`1<System.Boolean>
			Default Value: 
		Parameter 4:
			Name: halfTileBounds
			Type: ProjectM.BoundsMinMax
			Default Value: 
		Parameter 5:
			Name: calculatedResultHeights
			Type: System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID, System.Collections.Generic.List`1<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.TileHeightData>>>
			Default Value: 
		Parameter 6:
			Name: collisionFilter
			Type: ProjectM.Physics.CollisionFilterFlags
			Default Value: 
	Method: SetupPhysicsWorld:
		Accessibility: Private
		Return Type: Unity.Physics.CollisionWorld
		File Offset 0x02C2E7E0
		Ram Offset 0x182c2f9e0
		Virtual Method Slot: 65535

	Method: ShutdownPhysicsWorld:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C2EA80
		Ram Offset 0x182c2fc80
		Virtual Method Slot: 65535

	Method: BuildEntityData:
		Accessibility: Assembly
		Return Type: Unity.Collections.NativeList`1<ProjectM.Tiles.TileHeightsConversionSystem/EntityData>
		File Offset 0x02C2D1B0
		Ram Offset 0x182c2e3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameObjectLookup
			Type: ProjectM.GameObjectLookupConversionSystem
			Default Value: 
		Parameter 1:
			Name: dstEntityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: hitEntities
			Type: Unity.Collections.NativeArray`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 3:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C2F170
		Ram Offset 0x182c30370
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__6_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C2ECC0
		Ram Offset 0x182c2fec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: networkedComponent
			Type: ProjectM.Network.NetworkedComponent
			Default Value: 
		Parameter 2:
			Name: tileModel
			Type: ProjectM.Tiles.TileModelComponent
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
