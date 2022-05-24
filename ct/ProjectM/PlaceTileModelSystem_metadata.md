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
		File Offset 0x025A78B0
		Ram Offset 0x1825a8ab0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x025A8040
		Ram Offset 0x1825a9240
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x025A8090
		Ram Offset 0x1825a9290
		Virtual Method Slot: 13

	Method: TryDoStuff:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x025A86A0
		Ram Offset 0x1825a98a0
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
		File Offset 0x025A9520
		Ram Offset 0x1825aa720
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
		File Offset 0x025A26E0
		Ram Offset 0x1825a38e0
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
		File Offset 0x025A5DA0
		Ram Offset 0x1825a6fa0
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
		File Offset 0x025AA6A0
		Ram Offset 0x1825ab8a0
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
		File Offset 0x025A6FC0
		Ram Offset 0x1825a81c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkIdToEntityMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
			Default Value: 
	Method: HandleCancelEditTileModelEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025A3F20
		Ram Offset 0x1825a5120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkIdToEntityMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
			Default Value: 
	Method: HandleConnectionChangedEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025A4280
		Ram Offset 0x1825a5480
		Virtual Method Slot: 65535

	Method: HandleMoveTileModelEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025A4F40
		Ram Offset 0x1825a6140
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
		File Offset 0x025A4550
		Ram Offset 0x1825a5750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkIdToEntityMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
			Default Value: 
	Method: HandleRepairTileModelEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025A6600
		Ram Offset 0x1825a7800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkIdToEntityMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
			Default Value: 
	Method: HandleBuildWallpaperEvents:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x025A33E0
		Ram Offset 0x1825a45e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: networkIdToEntityMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId, Unity.Entities.Entity>
			Default Value: 
	Method: HasUnlockedBlueprint:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x025A7490
		Ram Offset 0x1825a8690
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
		File Offset 0x025A9720
		Ram Offset 0x1825aa920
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
		File Offset 0x025AACD0
		Ram Offset 0x1825abed0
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
		File Offset 0x025AAFE0
		Ram Offset 0x1825ac1e0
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
		File Offset 0x025AA200
		Ram Offset 0x1825ab400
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
		File Offset 0x025A9800
		Ram Offset 0x1825aaa00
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
		File Offset 0x025A9370
		Ram Offset 0x1825aa570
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
		File Offset 0x025A9B60
		Ram Offset 0x1825aad60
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
		File Offset 0x025A9C80
		Ram Offset 0x1825aae80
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
		File Offset 0x025AA0B0
		Ram Offset 0x1825ab2b0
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
		File Offset 0x025AA500
		Ram Offset 0x1825ab700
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
		File Offset 0x025AA640
		Ram Offset 0x1825ab840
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
		File Offset 0x025AA5D0
		Ram Offset 0x1825ab7d0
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
		File Offset 0x025AA290
		Ram Offset 0x1825ab490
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
		File Offset 0x025A9BB0
		Ram Offset 0x1825aadb0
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
		File Offset 0x025A9C20
		Ram Offset 0x1825aae20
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
		File Offset 0x025AA310
		Ram Offset 0x1825ab510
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
		File Offset 0x025AA420
		Ram Offset 0x1825ab620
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
		File Offset 0x025A24B0
		Ram Offset 0x1825a36b0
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
		File Offset 0x025A2650
		Ram Offset 0x1825a3850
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
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x025A7800
		Ram Offset 0x1825a8a00
		Virtual Method Slot: 4
