Type: ProjectM.CastleBuilding.Placement.FullPlacementJobData:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: SpatialLookupParams
		Type: ProjectM.Tiles.SpatialLookupParams
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ServerDebugSettings
		Type: ProjectM.SyncedServerDebugSettings
		Offset in Defining Type: 0x50
		Has Default: False

	Field: ServerGameBalanceSettings
		Type: ProjectM.ServerGameBalanceSettings
		Offset in Defining Type: 0x74
		Has Default: False

	Field: IsServer
		Type: System.Boolean
		Offset in Defining Type: 0x65C
		Has Default: False

	Field: PrefabMap
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity>
		Offset in Defining Type: 0x660
		Has Default: False

	Field: GetUserOwner
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.UserOwner>
		Offset in Defining Type: 0x670
		Has Default: False

	Field: GetTeam
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team>
		Offset in Defining Type: 0x690
		Has Default: False

	Field: GetPrefab
		Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.Prefab>
		Offset in Defining Type: 0x6B0
		Has Default: False

	Field: GetDestroy
		Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag>
		Offset in Defining Type: 0x6D0
		Has Default: False

	Field: GetPrefabGUID
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID>
		Offset in Defining Type: 0x6F0
		Has Default: False

	Field: GetTilePosition
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition>
		Offset in Defining Type: 0x710
		Has Default: False

	Field: GetLocalToWorld
		Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld>
		Offset in Defining Type: 0x730
		Has Default: False

	Field: GetAllyPermissions
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.AllyPermission>
		Offset in Defining Type: 0x750
		Has Default: False

	Field: GetControlledBy
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.ControlledBy>
		Offset in Defining Type: 0x778
		Has Default: False

	Field: GetTranslation
		Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation>
		Offset in Defining Type: 0x798
		Has Default: False

	Field: GetLastTranslation
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.LastTranslation>
		Offset in Defining Type: 0x7B8
		Has Default: False

	Field: GetRotation
		Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation>
		Offset in Defining Type: 0x7D8
		Has Default: False

	Field: GetStaticTransformCompatible
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.StaticTransformCompatible>
		Offset in Defining Type: 0x7F8
		Has Default: False

	Field: GetDestroyAfterDuration
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.DestroyAfterDurationCounter>
		Offset in Defining Type: 0x818
		Has Default: False

	Field: GetTileData
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData>
		Offset in Defining Type: 0x838
		Has Default: False

	Field: GetTilePlacementTag
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePlacementTag>
		Offset in Defining Type: 0x858
		Has Default: False

	Field: GetTileCastleAreaTag
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileCastleAreaTag>
		Offset in Defining Type: 0x878
		Has Default: False

	Field: GetIsPreviewingPlacement
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.IsPreviewingPlacement>
		Offset in Defining Type: 0x898
		Has Default: False

	Field: GetRestrictionArea
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Tiles.RestrictPlacementArea>
		Offset in Defining Type: 0x8B8
		Has Default: False

	Field: GetDead
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead>
		Offset in Defining Type: 0x8D8
		Has Default: False

	Field: GetNetworkedPrefabChildren
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Tiles.NetworkedPrefabChildren>
		Offset in Defining Type: 0x8F8
		Has Default: False

	Field: GetLinkedEntityGroup
		Type: Unity.Entities.BufferFromEntity`1<Unity.Entities.LinkedEntityGroup>
		Offset in Defining Type: 0x918
		Has Default: False

	Field: GetBakedPlacementTiles
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.Tiles.BakedPlacementTiles>
		Offset in Defining Type: 0x940
		Has Default: False

	Field: GetBakedPlacementTilesBounds
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.Tiles.BakedPlacementTilesBounds>
		Offset in Defining Type: 0x968
		Has Default: False

	Field: GetEditableTileModel
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.EditableTileModel>
		Offset in Defining Type: 0x990
		Has Default: False

	Field: GetUpgradeableFromTileModel
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.UpgradeableFromTileModel>
		Offset in Defining Type: 0x9B0
		Has Default: False

	Field: GetAttachSettings
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleBuildingAttachSettings>
		Offset in Defining Type: 0x9D0
		Has Default: False

	Field: GetAttachToParentsBuffer
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer>
		Offset in Defining Type: 0x9F0
		Has Default: False

	Field: GetAttachedChildrenBuffer
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer>
		Offset in Defining Type: 0xA18
		Has Default: False

	Field: TerrainChunks
		Type: ProjectM.Terrain.TerrainChunkLookup
		Offset in Defining Type: 0xA40
		Has Default: False

	Field: TeamsFromCastleArea
		Type: Unity.Collections.NativeHashMap`2<ProjectM.CastleBuilding.CastleArea,Unity.Entities.Entity>
		Offset in Defining Type: 0xA50
		Has Default: False

	Field: GetCastleAreas
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ControllableAreaIdBuffer>
		Offset in Defining Type: 0xA60
		Has Default: False

	Field: GetCastleAreaConnection
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleAreaConnection>
		Offset in Defining Type: 0xA88
		Has Default: False

	Field: GetPlacementRulesSettings
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleAreaRequirement>
		Offset in Defining Type: 0xAA8
		Has Default: False

	Field: GetCastleFloor
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor>
		Offset in Defining Type: 0xAC8
		Has Default: False

	Field: GetCastleHeart
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleHeart>
		Offset in Defining Type: 0xAE8
		Has Default: False

	Field: GetServantCoffinstation
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.ServantCoffinstation>
		Offset in Defining Type: 0xB08
		Has Default: False

	Field: GetCastleLimited
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleLimited>
		Offset in Defining Type: 0xB28
		Has Default: False

	Field: GetUserHeartCount
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.UserHeartCount>
		Offset in Defining Type: 0xB48
		Has Default: False

	Field: GetInteractedUpon
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.InteractedUpon>
		Offset in Defining Type: 0xB68
		Has Default: False

	Field: GetCastleHeartConnection
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleHeartConnection>
		Offset in Defining Type: 0xB88
		Has Default: False

	Field: GetPrefabSetBuffer
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.PrefabSetBuffer>
		Offset in Defining Type: 0xBA8
		Has Default: False

	Field: ApplyPlacementHistoryTileModelsToCreate
		Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData>
		Offset in Defining Type: 0xBD0
		Has Default: False

	Field: ApplyPlacementHistoryTileModelsToMove
		Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData>
		Offset in Defining Type: 0xBE0
		Has Default: False

	Field: GetBlueprintData
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.BlueprintData>
		Offset in Defining Type: 0xBF0
		Has Default: False

	Field: GetDismantleDestroyData
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.DismantleDestroyData>
		Offset in Defining Type: 0xC10
		Has Default: False

	Field: GetPylonstation
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Pylonstation>
		Offset in Defining Type: 0xC30
		Has Default: False

	Field: NetworkedSequencePrefab
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0xC50
		Has Default: False

	Field: CastleTeamPrefab
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0xC58
		Has Default: False

	Field: SpawnCommandBuffer
		Type: EntityCommandBufferSafe
		Offset in Defining Type: 0xC60
		Has Default: False

	Field: DestroyCommandBuffer
		Type: EntityCommandBufferSafe
		Offset in Defining Type: 0xC70
		Has Default: False

	Field: ProfilerMarker_FetchAllPlacementDatas
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xC80
		Has Default: False

	Field: ProfilerMarker_SpatialLookup
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xC88
		Has Default: False

	Field: TeamChecker
		Type: ProjectM.TeamChecker
		Offset in Defining Type: 0xC90
		Has Default: False

	Field: ServerTime
		Type: System.Double
		Offset in Defining Type: 0xD90
		Has Default: False

	Field: GetMapZoneData
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Terrain.MapZoneData>
		Offset in Defining Type: 0xD98
		Has Default: False

	Field: GetMapZonePolygonVertexElement
		Type: Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.MapZonePolygonVertexElement>
		Offset in Defining Type: 0xDB8
		Has Default: False

	Field: GetRestrictPlacementToMapZones
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.Placement.RestrictPlacementToMapZones>
		Offset in Defining Type: 0xDE0
		Has Default: False

	Field: GetCastleBuildingAllowReplaceSelf
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleBuildingAllowReplaceSelf>
		Offset in Defining Type: 0xE00
		Has Default: False

	Field: GetCastleBuildingMaxRange
		Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleBuildingMaxRange>
		Offset in Defining Type: 0xE20
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.CastleBuilding.Placement.FullPlacementJobData
		File Offset 0x02265220
		Ram Offset 0x182266420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemBase
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
		Parameter 1:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 2:
			Name: serverDebugSettings
			Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
			Default Value: 
		Parameter 3:
			Name: serverGameBalanceSettings
			Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
			Default Value: 
		Parameter 4:
			Name: serverTime
			Type: SingletonAccessor`1<ProjectM.ServerTime>
			Default Value: 
		Parameter 5:
			Name: tileModelSpatialLookup
			Type: ProjectM.Tiles.ITileModelSpatialLookupMap
			Default Value: 
		Parameter 6:
			Name: terrainChunks
			Type: ProjectM.Terrain.TerrainChunkLookup
			Default Value: 
		Parameter 7:
			Name: teamsFromCastleArea
			Type: Unity.Collections.NativeHashMap`2<ProjectM.CastleBuilding.CastleArea, Unity.Entities.Entity>
			Default Value: 
		Parameter 8:
			Name: applyPlacementHistoryTileModelsToCreate
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData>
			Default Value: 
		Parameter 9:
			Name: applyPlacementHistoryTileModelsToMove
			Type: Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData>
			Default Value: 
		Parameter 10:
			Name: spawnCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 11:
			Name: destroyCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 12:
			Name: cachedTeamsChecked
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
	Method: CreateGetPlacementJobData:
		Accessibility: Public
		Return Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
		File Offset 0x02264B30
		Ram Offset 0x182265d30
		Virtual Method Slot: 65535

	Method: CreateApplyPlacementJobData:
		Accessibility: Public
		Return Type: ProjectM.CastleBuilding.Placement.ApplyPlacementResult/JobData
		File Offset 0x02264770
		Ram Offset 0x182265970
		Virtual Method Slot: 65535
