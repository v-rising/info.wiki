Type: <>c__DisplayClass_UpdateMapIconPositions


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_UpdateMapIconPositions
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.PrefabGUID& prefabGUID, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, ProjectM.MapIconData& mapIconData)
		ulong local6 = 0
		ulong local7 = 0

		if ( != local6)

		    System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		    if (boolean != False)

		        T item = .Item
		          = .
		    endif
            

		    System.Boolean boolean2 = .TryGetSyncedEntity(local7) //(Entity& entity)

		    if (boolean2 == False)
                goto INSN_181D71FE8
            endif

		    [instruction error - managed method being called is null]

		    if (boolean2 != False)
                goto INSN_181D727BD
            endif

		    INSN_181D71FE8:
		      = translation.

		    System.Boolean boolean3 = .TryFindZoneForPosition()

		    if (boolean3 == False)
                goto INSN_181D727BD
            endif

		    if (this.currentZoneType != boolean3)
                goto INSN_181D727BD
            endif

		    if ( != local7)
                goto INSN_181D720B9
            endif

		    [instruction error - managed method being called is null]

		    if (boolean3 == False)
                goto INSN_181D720B9
            endif
		      = translation.
		    System.Single visionRange = this.visionRange
		    System.Single single = this.playerTranslation.z

		    if ( > visionRange)
                goto INSN_181D727BD
            endif

		    INSN_181D720B9:
		      = translation.

		    UnityEngine.Vector3 anchoredPosition = ProjectM.MapUtils.GetAnchoredPosition()
		    System.Single single2 = anchoredPosition.z
		    System.Single single3 = this.playerAnchoredPosition.z

		    [instruction error - managed method being called is null]
		      = single3.

		    [instruction error - managed method being called is null]
		      = single3.
		    single = local21
		    ulong local29 = 0

		    if ( != local7)
                goto INSN_181D72241
            endif

		    if (local29 > this.nonClampMaxDist)
                goto INSN_181D727A4
            endif

		    INSN_181D72241:

		    if (local29 <= this.clampDist)
                goto INSN_181D72396
            endif
		    System.Single single4 = this.playerAnchoredPosition.z

		    [instruction error - managed method being called is null]
		      = single2.

		    Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		    System.Single single5 = float3.z
		    System.Single single6 = this.playerAnchoredPosition.z

		    [instruction error - managed method being called is null]
		      = single6.

		    [instruction error - managed method being called is null]
		      = single6.

		    INSN_181D72396:

		    System.Boolean boolean4 = .HasComponent(entity) //(Entity entity)

		    if (boolean4 == False)
                goto INSN_181D72424
            endif
		    Unity.Entities.Entity localUserEntity = this.localUserEntity

		    System.Boolean boolean5 = .HasComponent(localUserEntity) //(Entity entity)

		    if (boolean5 == False)
                goto INSN_181D727A4
            endif

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    System.Boolean boolean6 = ProjectM.UI.MapMenuMapper.MapIconTargetIsInUserRespawnPointOwnerBuffer()

		    if (boolean6 == False)
                goto INSN_181D727A4
            endif

		    INSN_181D72424:

		    System.Boolean boolean7 = .HasTeam(entity) //(Entity entity)

		    if (boolean7 == False)
                goto INSN_181D7253D
            endif

		    ProjectM.Team team = .GetTeam()
		      = team.
		      = this.
		      = team.

		    System.Boolean isAllies = .IsAllies()

		    System.Boolean boolean8 = .HasComponent(entity) //(Entity entity)

		    if (boolean8 == False)
                goto INSN_181D72505
            endif

		    ProjectM.TeamBoundMapIcon item3 = .Item

		    if (item3 != 1)
                goto INSN_181D724F7
            endif

		    if (isAllies == False)
                goto INSN_181D727A4
            endif

		    INSN_181D724F7:

		    if (item3 != 2)
                goto INSN_181D72505
            endif

		    if (isAllies != False)
                goto INSN_181D727A4
            endif

		    INSN_181D72505:

		    System.Int32 alliedUsersCount = .GetAlliedUsersCount()

		    if (alliedUsersCount == 0)
                goto INSN_181D7253A
            endif

		    INSN_181D7253A:

		    INSN_181D7253D:

		    System.Boolean boolean9 = .HasComponent(entity) //(Entity entity)

		    if (boolean9 == False)
                goto INSN_181D72589
            endif

		    T item4 = .Item
		      = .

		    INSN_181D72589:

		    System.Boolean boolean10 = .HasComponent(local7) //(Entity entity)

		    if (boolean10 == False)
                goto INSN_181D7266E
            endif

		    T item5 = .Item

		    System.Boolean boolean11 = .CanBuild()
		    System.Boolean local66 = boolean11 == False

		    System.Boolean boolean12 = .HasComponent(local7) //(Entity entity)

		    if (boolean12 == False)
                goto INSN_181D7266E
            endif

		    T item6 = .Item
		    ulong local69 = 0
		      = .

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (item6 == 0)
                goto INSN_181D72667
            endif
		    System.Int64 local71 = 1

		    INSN_181D72667:
		    local71 += 1

		    INSN_181D7266E:

		    System.Boolean boolean13 = .HasComponent(entity) //(Entity entity)

		    if (boolean13 == False)
                goto INSN_181D726D4
            endif

		    System.Boolean boolean14 = .HasComponent(entity) //(Entity entity)

		    if (boolean14 == False)
                goto INSN_181D726D4
            endif

		    ProjectM.EntityOwner item7 = .Item

		    [instruction error - managed method being called is null]

		    INSN_181D726D4:
		    ulong local80 = 0

		    .Add(local80) //(T& value)

		    INSN_181D727A4:

		    INSN_181D727BD:
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_UpdateMapIconPositions
	System.Void ReadFromDisplayClass(ProjectM.UI.MiniMapHUDSystem/<>c__DisplayClass21_0 displayClass)
		Unity.Entities.Entity localPlayerEntity = displayClass.localPlayerEntity
		ProjectM.WorldZoneCollection worldZones = displayClass.worldZones
		this.localPlayerEntity = localPlayerEntity
		ProjectM.Terrain.WorldZone currentZoneType = displayClass.currentZoneType
		Unity.Collections.NativeArray`1<ProjectM.Terrain.WorldZoneId> worldZoneIds = displayClass.worldZones.WorldZoneIds
		this.currentZoneType = currentZoneType
		System.Single single = displayClass.playerTranslation.z
		this.worldZones = worldZones
		Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunkMetadata> terrainChunkMetadatas = displayClass.worldZones.TerrainChunkMetadatas
		this.worldZones.WorldZoneIds = worldZoneIds
		System.Single single2 = displayClass.worldToAnchoredSpace.m01
		this.worldZones.TerrainChunkMetadatas = terrainChunkMetadatas
		UnityEngine.Matrix4x4 worldToAnchoredSpace = displayClass.worldToAnchoredSpace
		this.playerTranslation.z = single
		System.Single visionRange = displayClass.visionRange
		this.worldToAnchoredSpace = worldToAnchoredSpace
		this.visionRange = visionRange
		System.Single single3 = displayClass.playerAnchoredPosition.z
		System.Single single4 = displayClass.worldToAnchoredSpace.m02
		this.worldToAnchoredSpace.m01 = single2
		System.Single single5 = displayClass.worldToAnchoredSpace.m03
		this.worldToAnchoredSpace.m02 = single4
		Unity.Entities.BufferFromEntity`1<ProjectM.RespawnPointOwnerBuffer> getRespawnPointOwnerBuffer = displayClass.getRespawnPointOwnerBuffer
		this.playerAnchoredPosition.z = single3
		System.Single clampDist = displayClass.clampDist
		this.getRespawnPointOwnerBuffer = getRespawnPointOwnerBuffer
		this.clampDist = clampDist
		System.Single nonClampMaxDist = displayClass.nonClampMaxDist
		this.worldToAnchoredSpace.m03 = single5
		this.nonClampMaxDist = nonClampMaxDist
		Unity.Entities.Entity localUserEntity = displayClass.localUserEntity
		  = displayClass.
		this.localUserEntity = localUserEntity
		  = displayClass.
		this. = single5
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = displayClass.teamChecker._TeamsChecked
		ProjectM.TeamCheckerMain teamChecker = displayClass.teamChecker
		this.teamChecker = teamChecker
		ProjectM.Team localPlayerTeam = displayClass.localPlayerTeam
		this.teamChecker._TeamsChecked = _TeamsChecked
		this.localPlayerTeam = localPlayerTeam
		Unity.Collections.NativeList`1<ProjectM.UI.MapIconRenderData> mapIconRenderData = displayClass.mapIconRenderData
		this. = localUserEntity
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		this.mapIconRenderData = mapIconRenderData
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_UpdateMapIconPositions
	System.Void WriteToDisplayClass(ProjectM.UI.MiniMapHUDSystem/<>c__DisplayClass21_0 displayClass)
		ProjectM.WorldZoneCollection worldZones = this.worldZones
		displayClass.localPlayerEntity = constant2
		ProjectM.Terrain.WorldZone currentZoneType = this.currentZoneType
		Unity.Collections.NativeArray`1<ProjectM.Terrain.WorldZoneId> worldZoneIds = this.worldZones.WorldZoneIds
		displayClass.currentZoneType = currentZoneType
		System.Single single = this.playerTranslation.z
		displayClass.worldZones = worldZones
		Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunkMetadata> terrainChunkMetadatas = this.worldZones.TerrainChunkMetadatas
		displayClass.worldZones.WorldZoneIds = worldZoneIds
		System.Single single2 = this.worldToAnchoredSpace.m01
		displayClass.worldZones.TerrainChunkMetadatas = terrainChunkMetadatas
		UnityEngine.Matrix4x4 worldToAnchoredSpace = this.worldToAnchoredSpace
		displayClass.playerTranslation.z = single
		System.Single visionRange = this.visionRange
		displayClass.worldToAnchoredSpace = worldToAnchoredSpace
		displayClass.visionRange = visionRange
		System.Single single3 = this.playerAnchoredPosition.z
		System.Single single4 = this.worldToAnchoredSpace.m02
		displayClass.worldToAnchoredSpace.m01 = single2
		System.Single single5 = this.worldToAnchoredSpace.m03
		displayClass.worldToAnchoredSpace.m02 = single4
		Unity.Entities.BufferFromEntity`1<ProjectM.RespawnPointOwnerBuffer> getRespawnPointOwnerBuffer = this.getRespawnPointOwnerBuffer
		displayClass.playerAnchoredPosition.z = single3
		System.Single clampDist = this.clampDist
		displayClass.getRespawnPointOwnerBuffer = getRespawnPointOwnerBuffer
		displayClass.clampDist = clampDist
		System.Single nonClampMaxDist = this.nonClampMaxDist
		displayClass.worldToAnchoredSpace.m03 = single5
		displayClass.nonClampMaxDist = nonClampMaxDist
		Unity.Entities.Entity localUserEntity = this.localUserEntity
		  = this.
		displayClass.localUserEntity = localUserEntity
		  = this.
		displayClass. = single5
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = this.teamChecker._TeamsChecked
		ProjectM.TeamCheckerMain teamChecker = this.teamChecker
		displayClass.teamChecker = teamChecker
		ProjectM.Team localPlayerTeam = this.localPlayerTeam
		displayClass.teamChecker._TeamsChecked = _TeamsChecked
		displayClass.localPlayerTeam = localPlayerTeam
		Unity.Collections.NativeList`1<ProjectM.UI.MapIconRenderData> mapIconRenderData = this.mapIconRenderData
		displayClass. = localUserEntity
		System.Double serverTime = this.serverTime
		displayClass.serverTime = serverTime
		displayClass.mapIconRenderData = mapIconRenderData
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_UpdateMapIconPositions
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_UpdateMapIconPositions/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_UpdateMapIconPositions
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_UpdateMapIconPositions/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.PrefabGUID prefabGUID = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    ProjectM.MapIconData mapIconData = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_UpdateMapIconPositions
	System.Void ScheduleTimeInitialize(ProjectM.UI.MiniMapHUDSystem componentSystem, ProjectM.UI.MiniMapHUDSystem/<>c__DisplayClass21_0 displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MiniMapHUDSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass21_0 displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MapIconTargetEntity> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.MapIconTargetEntity>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_MapIconTargetEntity_0 = constant19
		this._ComponentDataFromEntity_MapIconTargetEntity_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpawnLocationSelector> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.SpawnLocationSelector>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_SpawnLocationSelector_1 = constant23
		this._ComponentDataFromEntity_SpawnLocationSelector_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TeamBoundMapIcon> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.TeamBoundMapIcon>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_TeamBoundMapIcon_2 = constant27
		this._ComponentDataFromEntity_TeamBoundMapIcon_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.WaypointMapIcon> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.WaypointMapIcon>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_WaypointMapIcon_3 = constant31
		this._ComponentDataFromEntity_WaypointMapIcon_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleHeart> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleHeart>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_CastleHeart_4 = constant35
		this._ComponentDataFromEntity_CastleHeart_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Pylonstation> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.Pylonstation>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_Pylonstation_5 = constant39
		this._ComponentDataFromEntity_Pylonstation_5.m_Cache = m_Cache6

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ScreenEdgeIcon> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.ScreenEdgeIcon>()
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache
		this._ComponentDataFromEntity_ScreenEdgeIcon_6 = constant43
		this._ComponentDataFromEntity_ScreenEdgeIcon_6.m_Cache = m_Cache7

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.EntityOwner>()
		Unity.Entities.LookupCache m_Cache8 = componentDataFromEntity8.m_Cache
		this._ComponentDataFromEntity_EntityOwner_7 = constant45
		this._ComponentDataFromEntity_EntityOwner_7.m_Cache = m_Cache8
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_UpdateMapIconPositions
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_UpdateMapIconPositions/ProjectM.UI.RunWithoutJobSystem_00000F2A$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_UpdateMapIconPositions
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_UpdateMapIconPositions <>c__DisplayClass_UpdateMapIconPositions = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_UpdateMapIconPositions>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.MiniMapHUDSystem/ProjectM.UI.<>c__DisplayClass_UpdateMapIconPositions>()
		return


