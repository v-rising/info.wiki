Type: JobData


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.Placement.ApplyPlacementResult/JobData
	static ProjectM.CastleBuilding.Placement.ApplyPlacementResult/JobData Create(Unity.Entities.ComponentSystemBase systemBase, ProjectM.PrefabCollectionSystem prefabCollectionSystem, SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> serverDebugSettings, Unity.Collections.NativeHashMap`2<ProjectM.CastleBuilding.CastleArea,Unity.Entities.Entity> teamsFromCastleArea, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> applyPlacementHistoryTileModelsToCreate, Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> applyPlacementHistoryTileModelsToMove, EntityCommandBufferSafe spawnCommandBuffer, EntityCommandBufferSafe destroyCommandBuffer, Unity.Collections.NativeList`1<Unity.Entities.Entity> cachedTeamsChecked)
		ulong local9 = 0
		ulong local10 = 0

		ProjectM.SyncedServerDebugSettings local12 = ProjectM.SyncedServerDebugSettings.GetSmart()
		System.Boolean local13 = local12.EveryoneIsAdmin
		System.Boolean local14 = local12.AllWaypointsUnlocked
		System.Boolean local15 = local12._Initialized
		System.Int64 local17 = 1

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UserOwner> local18 = .GetComponentDataFromEntity<ProjectM.UserOwner>()
		System.Int64 local19 = 1
		Unity.Entities.LookupCache local20 = local18.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> local21 = .GetComponentDataFromEntity<ProjectM.Team>()
		System.Int64 local22 = 1
		Unity.Entities.LookupCache local23 = local21.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.BlueprintData> local24 = .GetComponentDataFromEntity<ProjectM.BlueprintData>()
		System.Int64 local25 = 1
		Unity.Entities.LookupCache local26 = local24.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleAreaRequirement> local27 = .GetComponentDataFromEntity<ProjectM.CastleAreaRequirement>()
		System.Int64 local28 = 1
		Unity.Entities.LookupCache local29 = local27.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> local30 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		ulong local31 = 0
		Unity.Entities.LookupCache local32 = local30.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> local33 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		ulong local34 = 0
		Unity.Entities.LookupCache local35 = local33.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LastTranslation> local36 = .GetComponentDataFromEntity<ProjectM.LastTranslation>()
		ulong local37 = 0
		Unity.Entities.LookupCache local38 = local36.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> local39 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		ulong local40 = 0
		Unity.Entities.LookupCache local41 = local39.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.StaticTransformCompatible> local42 = .GetComponentDataFromEntity<ProjectM.StaticTransformCompatible>()
		Unity.Entities.LookupCache local43 = local42.m_Cache
		ulong local44 = 0

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.DismantleDestroyData> local45 = .GetComponentDataFromEntity<ProjectM.DismantleDestroyData>()
		ulong local46 = 0
		Unity.Entities.LookupCache local47 = local45.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.DestroyAfterDurationCounter> local48 = .GetComponentDataFromEntity<ProjectM.DestroyAfterDurationCounter>()
		ulong local49 = 0
		Unity.Entities.LookupCache local50 = local48.m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer> local51 = .GetBufferFromEntity<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer>()
		ulong local52 = 0
		  = local51.

		Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer> local53 = .GetBufferFromEntity<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer>()
		System.Int64 local54 = 1
		  = local53.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleHeart> local55 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleHeart>()
		ulong local56 = 0
		Unity.Entities.LookupCache local57 = local55.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleHeartConnection> local58 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleHeartConnection>()
		System.Int64 local59 = 1
		Unity.Entities.LookupCache local60 = local58.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> local61 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleFloor>()
		ulong local62 = 0
		Unity.Entities.LookupCache local63 = local61.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Pylonstation> local64 = .GetComponentDataFromEntity<ProjectM.Pylonstation>()
		ulong local65 = 0
		Unity.Entities.LookupCache local66 = local64.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ServantCoffinstation> local67 = .GetComponentDataFromEntity<ProjectM.ServantCoffinstation>()
		ulong local68 = 0
		Unity.Entities.LookupCache local69 = local67.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleLimited> local70 = .GetComponentDataFromEntity<ProjectM.CastleLimited>()
		Unity.Entities.LookupCache local71 = local70.m_Cache
		ulong local72 = 0

		Unity.Entities.Entity local73 = serverDebugSettings.NetworkedSequencePrefab
		ulong local74 = 0

		Unity.Entities.Entity local75 = serverDebugSettings.CastleTeamPrefab
		ulong local76 = 0

		ProjectM.TeamChecker local78 = ProjectM.TeamChecker.Create()
		System.Int64 local79 = 2
		System.Int32 local80 = local78._GetUnitTeam.m_TypeIndex


