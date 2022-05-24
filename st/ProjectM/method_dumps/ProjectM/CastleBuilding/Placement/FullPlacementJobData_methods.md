Type: FullPlacementJobData


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.FullPlacementJobData
	static ProjectM.CastleBuilding.Placement.FullPlacementJobData Create(Unity.Entities.ComponentSystemBase systemBase, ProjectM.PrefabCollectionSystem prefabCollectionSystem, SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> serverDebugSettings, SingletonAccessor`1<ProjectM.ServerGameBalanceSettings> serverGameBalanceSettings, SingletonAccessor`1<ProjectM.ServerTime> serverTime, ProjectM.Tiles.ITileModelSpatialLookupMap tileModelSpatialLookup, ProjectM.Terrain.TerrainChunkLookup terrainChunks, Unity.Collections.NativeHashMap`2<ProjectM.CastleBuilding.CastleArea,Unity.Entities.Entity> teamsFromCastleArea, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> applyPlacementHistoryTileModelsToCreate, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> applyPlacementHistoryTileModelsToMove, EntityCommandBufferSafe spawnCommandBuffer, EntityCommandBufferSafe destroyCommandBuffer, Unity.Collections.NativeList`1<Unity.Entities.Entity> cachedTeamsChecked)
		System.Int64 local13 = 0x14D0
		ulong local14 = 0
		System.Int64 local15 = 0xE40
		ulong local16 = 0

		if (local16 < local15)
		    local16 += local16

		    if (constant59 == ITileModelSpatialLookupMap)
                goto INSN_1848FDA81
            endif
		    local16 += 1
		endif
        
		System.Int64 local17 = 1
		  = serverDebugSettings.
		ulong local18 = 0

		ProjectM.SyncedServerDebugSettings local20 = ProjectM.SyncedServerDebugSettings.GetSmart()
		ulong local21 = 0
		System.Boolean local22 = local20.EveryoneIsAdmin
		System.Boolean local23 = local20.AllWaypointsUnlocked
		System.Boolean local24 = local20._Initialized

		ProjectM.ServerGameBalanceSettings local26 = ProjectM.ServerGameBalanceSettings.Get()
		System.Int64 local27 = 0x5E8
		ulong local28 = 0

		Unity.Entities.World local29 = prefabCollectionSystem.World
		ulong local30 = 0

		System.Boolean local31 = ProjectM.WorldUtility.IsServerWorld(local29) //(World world)
		System.Int64 local32 = 1

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UserOwner> local33 = .GetComponentDataFromEntity<ProjectM.UserOwner>()
		System.Int64 local34 = 1
		Unity.Entities.LookupCache local35 = local33.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> local36 = .GetComponentDataFromEntity<ProjectM.Team>()
		System.Int64 local37 = 1
		Unity.Entities.LookupCache local38 = local36.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.Prefab> local39 = .GetComponentDataFromEntity<Unity.Entities.Prefab>()
		System.Int64 local40 = 1
		Unity.Entities.LookupCache local41 = local39.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> local42 = .GetComponentDataFromEntity<Unity.Entities.DestroyTag>()
		System.Int64 local43 = 1
		Unity.Entities.LookupCache local44 = local42.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> local45 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		System.Int64 local46 = 1
		Unity.Entities.LookupCache local47 = local45.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> local48 = .GetComponentDataFromEntity<ProjectM.TilePosition>()
		System.Int64 local49 = 1
		Unity.Entities.LookupCache local50 = local48.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld> local51 = .GetComponentDataFromEntity<Unity.Transforms.LocalToWorld>()
		System.Int64 local52 = 1
		Unity.Entities.LookupCache local53 = local51.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ControlledBy> local54 = .GetComponentDataFromEntity<ProjectM.ControlledBy>()
		System.Int64 local55 = 1
		Unity.Entities.LookupCache local56 = local54.m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.AllyPermission> local57 = .GetBufferFromEntity<ProjectM.AllyPermission>()
		ulong local58 = 0
		  = local57.

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> local59 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		ulong local60 = 0
		Unity.Entities.LookupCache local61 = local59.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LastTranslation> local62 = .GetComponentDataFromEntity<ProjectM.LastTranslation>()
		ulong local63 = 0
		Unity.Entities.LookupCache local64 = local62.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> local65 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		ulong local66 = 0
		Unity.Entities.LookupCache local67 = local65.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.StaticTransformCompatible> local68 = .GetComponentDataFromEntity<ProjectM.StaticTransformCompatible>()
		ulong local69 = 0
		Unity.Entities.LookupCache local70 = local68.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.DestroyAfterDurationCounter> local71 = .GetComponentDataFromEntity<ProjectM.DestroyAfterDurationCounter>()
		System.Int64 local72 = 1
		Unity.Entities.LookupCache local73 = local71.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> local74 = .GetComponentDataFromEntity<ProjectM.TileData>()
		System.Int64 local75 = 1
		Unity.Entities.LookupCache local76 = local74.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePlacementTag> local77 = .GetComponentDataFromEntity<ProjectM.TilePlacementTag>()
		System.Int64 local78 = 1
		Unity.Entities.LookupCache local79 = local77.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileCastleAreaTag> local80 = .GetComponentDataFromEntity<ProjectM.TileCastleAreaTag>()
		Unity.Entities.LookupCache local81 = local80.m_Cache
		System.Int64 local82 = 1

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.IsPreviewingPlacement> local83 = .GetComponentDataFromEntity<ProjectM.IsPreviewingPlacement>()
		System.Int64 local84 = 1
		Unity.Entities.LookupCache local85 = local83.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Tiles.RestrictPlacementArea> local86 = .GetComponentDataFromEntity<ProjectM.Tiles.RestrictPlacementArea>()
		System.Int64 local87 = 1
		Unity.Entities.LookupCache local88 = local86.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> local89 = .GetComponentDataFromEntity<ProjectM.Dead>()
		System.Int64 local90 = 1
		Unity.Entities.LookupCache local91 = local89.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Tiles.NetworkedPrefabChildren> local92 = .GetComponentDataFromEntity<ProjectM.Tiles.NetworkedPrefabChildren>()
		System.Int64 local93 = 1
		Unity.Entities.LookupCache local94 = local92.m_Cache

		Unity.Entities.BufferFromEntity`1<Unity.Entities.LinkedEntityGroup> local95 = .GetBufferFromEntity<Unity.Entities.LinkedEntityGroup>()
		System.Int64 local96 = 1
		  = local95.

		Unity.Entities.BufferFromEntity`1<ProjectM.Tiles.BakedPlacementTiles> local97 = .GetBufferFromEntity<ProjectM.Tiles.BakedPlacementTiles>()
		System.Int64 local98 = 1
		  = local97.

		Unity.Entities.BufferFromEntity`1<ProjectM.Tiles.BakedPlacementTilesBounds> local99 = .GetBufferFromEntity<ProjectM.Tiles.BakedPlacementTilesBounds>()
		System.Int64 local100 = 1
		  = local99.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EditableTileModel> local101 = .GetComponentDataFromEntity<ProjectM.EditableTileModel>()
		System.Int64 local102 = 1
		Unity.Entities.LookupCache local103 = local101.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UpgradeableFromTileModel> local104 = .GetComponentDataFromEntity<ProjectM.UpgradeableFromTileModel>()
		System.Int64 local105 = 1
		Unity.Entities.LookupCache local106 = local104.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleBuildingAttachSettings> local107 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleBuildingAttachSettings>()
		ulong local108 = 0
		Unity.Entities.LookupCache local109 = local107.m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer> local110 = .GetBufferFromEntity<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer>()
		ulong local111 = 0
		  = local110.

		Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer> local112 = .GetBufferFromEntity<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer>()
		System.Int64 local113 = 1
		  = local112.

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ControllableAreaIdBuffer> local114 = .GetBufferFromEntity<ProjectM.Terrain.ControllableAreaIdBuffer>()
		System.Int64 local115 = 1
		  = local114.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleAreaConnection> local116 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleAreaConnection>()
		System.Int64 local117 = 1
		Unity.Entities.LookupCache local118 = local116.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleAreaRequirement> local119 = .GetComponentDataFromEntity<ProjectM.CastleAreaRequirement>()
		System.Int64 local120 = 1
		Unity.Entities.LookupCache local121 = local119.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> local122 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleFloor>()
		Unity.Entities.LookupCache local123 = local122.m_Cache
		System.Int64 local124 = 1

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleHeart> local125 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleHeart>()
		ulong local126 = 0
		Unity.Entities.LookupCache local127 = local125.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleHeartConnection> local128 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleHeartConnection>()
		System.Int64 local129 = 1
		Unity.Entities.LookupCache local130 = local128.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ServantCoffinstation> local131 = .GetComponentDataFromEntity<ProjectM.ServantCoffinstation>()
		System.Int64 local132 = 1
		Unity.Entities.LookupCache local133 = local131.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleLimited> local134 = .GetComponentDataFromEntity<ProjectM.CastleLimited>()
		System.Int64 local135 = 1
		Unity.Entities.LookupCache local136 = local134.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.UserHeartCount> local137 = .GetComponentDataFromEntity<ProjectM.Network.UserHeartCount>()
		System.Int64 local138 = 1
		Unity.Entities.LookupCache local139 = local137.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.InteractedUpon> local140 = .GetComponentDataFromEntity<ProjectM.InteractedUpon>()
		System.Int64 local141 = 1
		Unity.Entities.LookupCache local142 = local140.m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.PrefabSetBuffer> local143 = .GetBufferFromEntity<ProjectM.PrefabSetBuffer>()
		System.Int64 local144 = 1
		  = local143.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.BlueprintData> local145 = .GetComponentDataFromEntity<ProjectM.BlueprintData>()
		Unity.Entities.LookupCache local146 = local145.m_Cache
		ulong local147 = 0

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.DismantleDestroyData> local148 = .GetComponentDataFromEntity<ProjectM.DismantleDestroyData>()
		ulong local149 = 0
		Unity.Entities.LookupCache local150 = local148.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Pylonstation> local151 = .GetComponentDataFromEntity<ProjectM.Pylonstation>()
		ulong local152 = 0
		Unity.Entities.LookupCache local153 = local151.m_Cache

		Unity.Entities.Entity local154 = serverDebugSettings.NetworkedSequencePrefab
		ulong local155 = 0

		Unity.Entities.Entity local156 = serverDebugSettings.CastleTeamPrefab
		ulong local157 = 0
		ulong local158 = 0
		System.Int32 constant203 = 1

		System.IntPtr local159 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FetchAllPlacementDatas", {'constant203' (constant value of type System.UInt16)}, local157, local158) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		ulong local160 = 0
		ulong local161 = 0
		System.Int32 constant207 = 1

		System.IntPtr local162 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SpatialLookup", {'constant207' (constant value of type System.UInt16)}, local160, local161) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		ulong local163 = 0

		ProjectM.TeamChecker local165 = ProjectM.TeamChecker.Create()
		System.Int64 local166 = 2
		System.Int32 local167 = local165._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.FullPlacementJobData
	ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData CreateGetPlacementJobData()
		ulong local1 = 0
		System.Int64 local3 = 0x5E8
		System.Int64 local7 = 2
		  = local1.
		System.Int32 128 = 128



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.FullPlacementJobData
	ProjectM.CastleBuilding.Placement.ApplyPlacementResult/JobData CreateApplyPlacementJobData()
		ulong local1 = 0
		System.Int64 local2 = 2
		  = local1.
		System.Int32 128 = 128


