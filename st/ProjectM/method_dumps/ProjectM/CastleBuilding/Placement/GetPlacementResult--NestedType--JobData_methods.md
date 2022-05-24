Type: JobData


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData
	static ProjectM.CastleBuilding.Placement.GetPlacementResult/JobData Create(Unity.Entities.ComponentSystemBase systemBase, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> serverDebugSettings, SingletonAccessor`1<ProjectM.ServerGameBalanceSettings> serverGameBalanceSettings, SingletonAccessor`1<ProjectM.ServerTime> serverTime, ProjectM.Tiles.ITileModelSpatialLookupMap tileModelSpatialLookup, ProjectM.Terrain.TerrainChunkLookup terrainChunks, Unity.Collections.NativeHashMap`2<ProjectM.CastleBuilding.CastleArea,Unity.Entities.Entity> teamsFromCastleArea, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> applyPlacementHistoryTileModelsToCreate, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> applyPlacementHistoryTileModelsToMove, Unity.Collections.NativeList`1<Unity.Entities.Entity> cachedTeamsChecked)
		System.Int64 local11 = 0x1400
		ulong local12 = 0
		System.Int64 local13 = 0xD70
		ulong local14 = 0

		if (local14 < local13)
		    local14 += local14

		    if (constant54 == ITileModelSpatialLookupMap)
                goto INSN_1846785A1
            endif
		    local14 += 1
		endif
        
		System.Int64 local15 = 1
		ulong local16 = 0

		ProjectM.SyncedServerDebugSettings local18 = ProjectM.SyncedServerDebugSettings.GetSmart()
		ulong local19 = 0
		System.Boolean local20 = local18.EveryoneIsAdmin
		System.Boolean local21 = local18.AllWaypointsUnlocked
		System.Boolean local22 = local18._Initialized

		ProjectM.ServerGameBalanceSettings local24 = ProjectM.ServerGameBalanceSettings.Get()
		System.Int64 local25 = 0x5E8
		ulong local26 = 0

		Unity.Entities.World local27 = prefabLookupMap.World
		ulong local28 = 0

		System.Boolean local29 = ProjectM.WorldUtility.IsServerWorld(local27) //(World world)
		System.Int64 local30 = 1

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld> local31 = .GetComponentDataFromEntity<Unity.Transforms.LocalToWorld>()
		System.Int64 local32 = 1
		Unity.Entities.LookupCache local33 = local31.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> local34 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		System.Int64 local35 = 1
		Unity.Entities.LookupCache local36 = local34.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> local37 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		System.Int64 local38 = 1
		Unity.Entities.LookupCache local39 = local37.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> local40 = .GetComponentDataFromEntity<ProjectM.TilePosition>()
		System.Int64 local41 = 1
		Unity.Entities.LookupCache local42 = local40.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePlacementTag> local43 = .GetComponentDataFromEntity<ProjectM.TilePlacementTag>()
		System.Int64 local44 = 1
		Unity.Entities.LookupCache local45 = local43.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileCastleAreaTag> local46 = .GetComponentDataFromEntity<ProjectM.TileCastleAreaTag>()
		System.Int64 local47 = 1
		Unity.Entities.LookupCache local48 = local46.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> local49 = .GetComponentDataFromEntity<ProjectM.TileData>()
		System.Int64 local50 = 1
		Unity.Entities.LookupCache local51 = local49.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.Prefab> local52 = .GetComponentDataFromEntity<Unity.Entities.Prefab>()
		System.Int64 local53 = 1
		Unity.Entities.LookupCache local54 = local52.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UserOwner> local55 = .GetComponentDataFromEntity<ProjectM.UserOwner>()
		System.Int64 local56 = 1
		Unity.Entities.LookupCache local57 = local55.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ControlledBy> local58 = .GetComponentDataFromEntity<ProjectM.ControlledBy>()
		System.Int64 local59 = 1
		Unity.Entities.LookupCache local60 = local58.m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.AllyPermission> local61 = .GetBufferFromEntity<ProjectM.AllyPermission>()
		System.Int64 local62 = 1
		  = local61.

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> local63 = .GetComponentDataFromEntity<Unity.Entities.DestroyTag>()
		System.Int64 local64 = 1
		Unity.Entities.LookupCache local65 = local63.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> local66 = .GetComponentDataFromEntity<ProjectM.Team>()
		System.Int64 local67 = 1
		Unity.Entities.LookupCache local68 = local66.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> local69 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		System.Int64 local70 = 1
		Unity.Entities.LookupCache local71 = local69.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.IsPreviewingPlacement> local72 = .GetComponentDataFromEntity<ProjectM.IsPreviewingPlacement>()
		System.Int64 local73 = 1
		Unity.Entities.LookupCache local74 = local72.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Tiles.RestrictPlacementArea> local75 = .GetComponentDataFromEntity<ProjectM.Tiles.RestrictPlacementArea>()
		System.Int64 local76 = 1
		Unity.Entities.LookupCache local77 = local75.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> local78 = .GetComponentDataFromEntity<ProjectM.Dead>()
		Unity.Entities.LookupCache local79 = local78.m_Cache
		System.Int64 local80 = 1

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Tiles.NetworkedPrefabChildren> local81 = .GetComponentDataFromEntity<ProjectM.Tiles.NetworkedPrefabChildren>()
		System.Int64 local82 = 1
		Unity.Entities.LookupCache local83 = local81.m_Cache

		Unity.Entities.BufferFromEntity`1<Unity.Entities.LinkedEntityGroup> local84 = .GetBufferFromEntity<Unity.Entities.LinkedEntityGroup>()
		System.Int64 local85 = 1
		  = local84.

		Unity.Entities.BufferFromEntity`1<ProjectM.Tiles.BakedPlacementTiles> local86 = .GetBufferFromEntity<ProjectM.Tiles.BakedPlacementTiles>()
		System.Int64 local87 = 1
		  = local86.

		Unity.Entities.BufferFromEntity`1<ProjectM.Tiles.BakedPlacementTilesBounds> local88 = .GetBufferFromEntity<ProjectM.Tiles.BakedPlacementTilesBounds>()
		System.Int64 local89 = 1
		  = local88.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EditableTileModel> local90 = .GetComponentDataFromEntity<ProjectM.EditableTileModel>()
		System.Int64 local91 = 1
		Unity.Entities.LookupCache local92 = local90.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UpgradeableFromTileModel> local93 = .GetComponentDataFromEntity<ProjectM.UpgradeableFromTileModel>()
		System.Int64 local94 = 1
		Unity.Entities.LookupCache local95 = local93.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleBuildingAttachSettings> local96 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleBuildingAttachSettings>()
		System.Int64 local97 = 1
		Unity.Entities.LookupCache local98 = local96.m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer> local99 = .GetBufferFromEntity<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer>()
		  = local99.
		System.Int64 local100 = 1

		Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer> local101 = .GetBufferFromEntity<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer>()
		System.Int64 local102 = 1
		  = local101.

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ControllableAreaIdBuffer> local103 = .GetBufferFromEntity<ProjectM.Terrain.ControllableAreaIdBuffer>()
		System.Int64 local104 = 1
		  = local103.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleAreaConnection> local105 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleAreaConnection>()
		System.Int64 local106 = 1
		Unity.Entities.LookupCache local107 = local105.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleAreaRequirement> local108 = .GetComponentDataFromEntity<ProjectM.CastleAreaRequirement>()
		System.Int64 local109 = 1
		Unity.Entities.LookupCache local110 = local108.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> local111 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleFloor>()
		System.Int64 local112 = 1
		Unity.Entities.LookupCache local113 = local111.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleHeart> local114 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleHeart>()
		System.Int64 local115 = 1
		Unity.Entities.LookupCache local116 = local114.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Pylonstation> local117 = .GetComponentDataFromEntity<ProjectM.Pylonstation>()
		System.Int64 local118 = 1
		Unity.Entities.LookupCache local119 = local117.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleHeartConnection> local120 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleHeartConnection>()
		Unity.Entities.LookupCache local121 = local120.m_Cache
		System.Int64 local122 = 1

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ServantCoffinstation> local123 = .GetComponentDataFromEntity<ProjectM.ServantCoffinstation>()
		System.Int64 local124 = 1
		Unity.Entities.LookupCache local125 = local123.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleLimited> local126 = .GetComponentDataFromEntity<ProjectM.CastleLimited>()
		System.Int64 local127 = 1
		Unity.Entities.LookupCache local128 = local126.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.UserHeartCount> local129 = .GetComponentDataFromEntity<ProjectM.Network.UserHeartCount>()
		System.Int64 local130 = 1
		Unity.Entities.LookupCache local131 = local129.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.InteractedUpon> local132 = .GetComponentDataFromEntity<ProjectM.InteractedUpon>()
		System.Int64 local133 = 1
		Unity.Entities.LookupCache local134 = local132.m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.PrefabSetBuffer> local135 = .GetBufferFromEntity<ProjectM.PrefabSetBuffer>()
		ulong local136 = 0
		ulong local137 = 0
		System.Int32 constant181 = 1
		  = local135.

		System.IntPtr local138 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("FetchAllPlacementDatas", {'constant181' (constant value of type System.UInt16)}, local136, local137) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		ulong local139 = 0
		ulong local140 = 0
		System.Int32 constant185 = 1

		System.IntPtr local141 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SpatialLookup", {'constant185' (constant value of type System.UInt16)}, local139, local140) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		ulong local142 = 0

		ProjectM.TeamChecker local144 = ProjectM.TeamChecker.Create()
		System.Int64 local145 = 2
		System.Int32 local146 = local144._GetUnitTeam.m_TypeIndex


