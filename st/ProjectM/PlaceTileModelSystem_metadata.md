Type: ProjectM.PlaceTileModelSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.PlaceTileModelSystem/BuildTileModelData

	Static Field: LogDebug
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _PlacementSystemData
		Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _ProgressionDependencySystem
		Type: ProjectM.ProgressionDependencySystem
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _TerrainManager
		Type: ProjectM.Terrain.TerrainManager
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _ServerDebugSettings
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _BuildTileQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _StartEditQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: _CancelEditQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: _MoveTileQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x100
		Has Default: False

	Field: _DismantleTileQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x110
		Has Default: False

	Field: _ConnectionChangedQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x120
		Has Default: False

	Field: _AbilityCastFinishedQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x130
		Has Default: False

	Field: _RepairTileQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x140
		Has Default: False

	Field: _BuildWallpaperQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x150
		Has Default: False

	Field: _SingletonEntityQuery_ServerTime_20
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x160
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A4ECD0
		Ram Offset 0x184a4f8d0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A4F460
		Ram Offset 0x184a50060
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04A4F4B0
		Ram Offset 0x184a500b0
		Virtual Method Slot: 13

	Method: TryDoStuff:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04A4FAC0
		Ram Offset 0x184a506c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: ProjectM.PlaceTileModelSystem/BuildTileModelData
			Default Value: 
		Parameter 1:
			Name: prefabMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 3:
			Name: terrainChunks
			Type: ProjectM.Terrain.TerrainChunkLookup
			Default Value: 
		Parameter 4:
			Name: prepareJobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData/PrepareJobData
			Default Value: 
		Parameter 5:
			Name: spawnCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 6:
			Name: destroyCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 7:
			Name: serverTime
			Type: System.Double
			Default Value: 
		Parameter 8:
			Name: placementResult
			Type: ProjectM.CastleBuilding.Placement.PlacementResult
			Default Value: 
		Parameter 9:
			Name: resourcesResult
			Type: ProjectM.CastleBuilding.Placement.PlacementResourcesResult
			Default Value: 
		Parameter 10:
			Name: placementJobParams
			Type: ProjectM.CastleBuilding.Placement.FullPlacementJobData
			Default Value: 
		Parameter 11:
			Name: placementAbility
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: ValidateTransformableInto:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04A50940
		Ram Offset 0x184a51540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: prefabMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: transformedTileModel
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HandleBuildTileModelEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A49B00
		Ram Offset 0x184a4a700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 1:
			Name: networkIdToEntityMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: terrainChunks
			Type: ProjectM.Terrain.TerrainChunkLookup
			Default Value: 
		Parameter 3:
			Name: prepareJobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData/PrepareJobData
			Default Value: 
	Method: HandlePlaceTileModelAbilityCastFinishedEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A4D1C0
		Ram Offset 0x184a4ddc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 1:
			Name: terrainChunks
			Type: ProjectM.Terrain.TerrainChunkLookup
			Default Value: 
		Parameter 2:
			Name: prepareJobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData/PrepareJobData
			Default Value: 
	Method: VerifyPathfinding:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A51AC0
		Ram Offset 0x184a526c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tileModelPrefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: targetPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: terrainChunks
			Type: ProjectM.Terrain.TerrainChunkLookup
			Default Value: 
	Method: HandleStartEditTileModelEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A4E3E0
		Ram Offset 0x184a4efe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkIdToEntityMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
			Default Value: 
	Method: HandleCancelEditTileModelEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A4B340
		Ram Offset 0x184a4bf40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkIdToEntityMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
			Default Value: 
	Method: HandleConnectionChangedEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A4B6A0
		Ram Offset 0x184a4c2a0
		Virtual Method Slot: 65535

	Method: HandleMoveTileModelEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A4C360
		Ram Offset 0x184a4cf60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkIdToEntityMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
			Default Value: 
		Parameter 1:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 2:
			Name: terrainChunks
			Type: ProjectM.Terrain.TerrainChunkLookup
			Default Value: 
		Parameter 3:
			Name: prepareJobData
			Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/SystemData/PrepareJobData
			Default Value: 
	Method: HandleDismantleTileModelEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A4B970
		Ram Offset 0x184a4c570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkIdToEntityMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
			Default Value: 
	Method: HandleRepairTileModelEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A4DA20
		Ram Offset 0x184a4e620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkIdToEntityMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
			Default Value: 
	Method: HandleBuildWallpaperEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A4A800
		Ram Offset 0x184a4b400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkIdToEntityMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
			Default Value: 
	Method: HasUnlockedBlueprint:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04A4E8B0
		Ram Offset 0x184a4f4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: user
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: prefab
			Type: Unity.Entities.Entity
			Default Value: 
	Method: VerifyAndGetTarget:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04A50B40
		Ram Offset 0x184a51740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkIdToEntityMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
			Default Value: 
		Parameter 1:
			Name: eventData
			Type: ProjectM.Network.INetworkEventWithTarget
			Default Value: 
		Parameter 2:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: VerifySharedCanStartEditOrDismantle:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A520F0
		Ram Offset 0x184a52cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemBase
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
		Parameter 1:
			Name: tileModelEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
	Method: VerifyTileModelNotBeingDissolved:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A52400
		Ram Offset 0x184a53000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: tileModelEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: VerifyEditableTileModel:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A51620
		Ram Offset 0x184a52220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: tileModelEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: VerifyBuildableWallpaperTargetWithOrientation:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A50C20
		Ram Offset 0x184a51820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: tileModelEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: targetOrientation
			Type: ProjectM.WallpaperOrientation
			Default Value: 
		Parameter 3:
			Name: parentBlueprintGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: objectSplits
			Type: ProjectM.ObjectSplits
			Default Value: 
		Parameter 5:
			Name: targetStyleData
			Type: ProjectM.WallpaperStyleData
			Default Value: 
	Method: ValidateCorrectWallpaperTypeAndOrientation:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04A50790
		Ram Offset 0x184a51390
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: tileModelEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: targetOrientation
			Type: ProjectM.WallpaperOrientation
			Default Value: 
		Parameter 3:
			Name: splitsPerStyle
			Type: ProjectM.ObjectSplits
			Default Value: 
	Method: VerifyCanBuildTileModels:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A50F80
		Ram Offset 0x184a51b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
	Method: VerifyCorrectOwnership:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A510A0
		Ram Offset 0x184a51ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: tileModelEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
	Method: VerifyCorrectTeam:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04A514D0
		Ram Offset 0x184a520d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: teamChecker
			Type: ProjectM.TeamCheckerMain
			Default Value: 
		Parameter 2:
			Name: tileModelEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
	Method: VerifyIfNoOneIsEditing:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A51920
		Ram Offset 0x184a52520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: tileModelEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: VerifyIfNotCurrentlyEditing:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04A51A60
		Ram Offset 0x184a52660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
	Method: VerifyIfNotBeingDismantled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A519F0
		Ram Offset 0x184a525f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: tileModelEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: VerifyIfCanMoveOrRotateAfterBuilt:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04A516B0
		Ram Offset 0x184a522b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: tileModelEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: VerifyCanDismantle:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A50FD0
		Ram Offset 0x184a51bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: tileModelEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: VerifyCanRepair:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A51040
		Ram Offset 0x184a51c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: tileModelEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: VerifyIfIsCurrentlyEditing:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A51730
		Ram Offset 0x184a52330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: tileModelEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
	Method: VerifyIfIsCurrentlyEditor:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04A51840
		Ram Offset 0x184a52440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: tileModelEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ClearEditing:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A498D0
		Ram Offset 0x184a4a4d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: tileModelEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetSnappedTranslation:
		Accessibility: Public
		Return Type: Unity.Transforms.Translation
		File Offset 0x04A49A70
		Ram Offset 0x184a4a670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: getTileData
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData>
			Default Value: 
		Parameter 1:
			Name: collisionWorld
			Type: Unity.Physics.CollisionWorld
			Default Value: 
		Parameter 2:
			Name: tileModelPrefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: translation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 4:
			Name: rotation
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x04A4EC20
		Ram Offset 0x184a4f820
		Virtual Method Slot: 4
