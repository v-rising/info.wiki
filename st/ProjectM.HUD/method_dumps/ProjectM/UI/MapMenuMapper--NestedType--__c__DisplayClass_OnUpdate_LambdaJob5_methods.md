Type: <>c__DisplayClass_OnUpdate_LambdaJob5


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.PrefabGUID& prefabGUID, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, ProjectM.MapIconData& mapIconData)
		ulong local7 = 0
		System.Int32 96 = 96

		System.Boolean boolean = .TryGet<ProjectM.ManagedMapIconData>()

		if (boolean != False)

		    if (constant45 != local7)

		        if ( != local7)
		        endif
                
		        System.Int64 local13 = 0xFFFFFFFF
		        ProjectM.Network.NetworkId empty = ProjectM.Network.NetworkId.Empty

		        Unity.Entities.EntityManager entityManager = .EntityManager
		        ProjectM.Terrain.TerrainManager terrainManager = this.terrainManager
		        //UNKNOWN CLASS OFFSET READ HERE
		        Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> _TerrainChunkMetadatas = terrainManager._TerrainChunkMetadatas

		        System.Boolean boolean2 = ProjectM.MapUtils.TryGetPositionWorldZone()

		        if (this.playerZoneType == boolean2)

		            Unity.Entities.EntityManager entityManager2 = .EntityManager

		            System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.MapIconTargetEntity>()

		            if (this.localPlayerExists != local7)

		                System.Boolean boolean4 = entityManager2.TryGetSyncedEntity(local7) //(Entity& entity)

		                if (boolean4 != False)
		                    Unity.Entities.Entity localPlayerEntity = this.localPlayerEntity

		                    [instruction error - managed method being called is null]

		                    if (boolean4 != False)
                                goto INSN_180808CF1
                            endif
		                endif
                        
		                System.Boolean local27 =  == local7

		                if (this.localPlayerExists == local27)
                            goto INSN_180808BC8
                        endif
		                  = boolean3.
		                  = this.
		                System.Single visionRange = this.visionRange

		                if (_TerrainChunkMetadatas > visionRange)
                            goto INSN_180808CF1
                        endif

		                INSN_180808BC8:

		                Unity.Entities.EntityManager entityManager3 = .EntityManager

		                System.Boolean boolean5 = .HasComponent<ProjectM.TeamBoundMapIcon>(entity) //(Entity entity)

		                if (boolean5 == False)
                            goto INSN_180808D2F
                        endif

		                Unity.Entities.EntityManager entityManager4 = .EntityManager

		                System.Boolean boolean6 = .HasComponent<ProjectM.Team>(entity) //(Entity entity)

		                if (boolean6 == False)
                            goto INSN_180808D2F
                        endif

		                Unity.Entities.EntityManager entityManager5 = .EntityManager

		                ProjectM.TeamBoundMapIcon componentData = .GetComponentData<ProjectM.TeamBoundMapIcon>(entity) //(Entity entity)
		                ProjectM.MapIconTeamSetting local38 = componentData.ShowFor

		                Unity.Entities.EntityManager entityManager6 = .EntityManager

		                ProjectM.Team componentData2 = .GetComponentData<ProjectM.Team>()
		                ProjectM.Team localPlayerTeam = this.localPlayerTeam
		                  = this.
		                  = componentData2.

		                System.Boolean isAllies = .IsAllies()

		                if (local38 != 1)
                            goto INSN_180808D1F
                        endif

		                if (isAllies != False)
                            goto INSN_180808D28
                        endif
		            endif
                    
		            return

		            INSN_180808D1F:

		            if (prefabGUID != 2)
                        goto INSN_180808D28
                    endif

		            if (boolean != False)
                        goto INSN_180808CF1
                    endif

		            INSN_180808D28:

		            INSN_180808D2F:

		            Unity.Entities.EntityManager entityManager7 = .EntityManager

		            System.Boolean boolean7 = .HasComponent<ProjectM.Team>(entity) //(Entity entity)

		            if (boolean7 == False)
                        goto INSN_180808E3B
                    endif

		            Unity.Entities.EntityManager entityManager8 = .EntityManager

		            ProjectM.Team componentData3 = .GetComponentData<ProjectM.Team>()
		              = componentData3.

		            System.Int32 alliedUsersCount = .GetAlliedUsersCount()

		            if (alliedUsersCount == 0)
                        goto INSN_180808E2F
                    endif
		              = this.
		            ProjectM.Team localPlayerTeam2 = this.localPlayerTeam

		            System.Boolean isAllies2 = .IsAllies(localPlayerTeam2, localPlayerTeam2) //(Team team, Team targetTeam)

		            INSN_180808E2F:

		            INSN_180808E3B:

		            Unity.Entities.EntityManager entityManager9 = .EntityManager

		            System.Boolean boolean8 = .HasComponent<ProjectM.PlayerMapIcon>(entity) //(Entity entity)

		            if (boolean8 == False)
                        goto INSN_180808F41
                    endif

		            Unity.Entities.EntityManager entityManager10 = .EntityManager

		            ProjectM.PlayerMapIcon componentData4 = .GetComponentData<ProjectM.PlayerMapIcon>()
		              = componentData4.
		              = componentData4.
		              = componentData4.

		            System.String string = .ToString()

		            System.String string2 = .FilterText()

		            Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		              = fixedString64.
		            System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014

		            INSN_180808F41:

		            Unity.Entities.EntityManager entityManager11 = .EntityManager

		            System.Boolean boolean9 = .HasComponent<ProjectM.WaypointMapIcon>(entity) //(Entity entity)

		            if (boolean9 == False)
                        goto INSN_180809011
                    endif

		            if ( == 2)
                        goto INSN_180809011
                    endif

		            Unity.Entities.EntityManager entityManager12 = .EntityManager

		            ProjectM.WaypointMapIcon componentData5 = .GetComponentData<ProjectM.WaypointMapIcon>()
		            System.Boolean unlocked = componentData5.Unlocked

		            if (unlocked == local7)
                        goto INSN_180808CF1
                    endif
		            System.Boolean unlocked2 = componentData5.Unlocked

		            INSN_180809011:

		            Unity.Entities.EntityManager entityManager13 = .EntityManager

		            System.Boolean boolean10 = .HasComponent<ProjectM.StartGraveyardMapIcon>(entity) //(Entity entity)

		            if (boolean10 != False)
                        goto INSN_180809073
                    endif

		            INSN_180809073:

		            Unity.Entities.EntityManager entityManager14 = .EntityManager

		            ProjectM.StartGraveyardMapIcon componentData6 = .GetComponentData<ProjectM.StartGraveyardMapIcon>(entity) //(Entity entity)

		            Unity.Entities.EntityManager entityManager15 = .EntityManager

		            System.Boolean boolean11 = .HasComponent<ProjectM.ScreenEdgeIcon>(entity) //(Entity entity)

		            if (boolean11 == False)
                        goto INSN_180809178
                    endif

		            Unity.Entities.EntityManager entityManager16 = .EntityManager

		            System.Boolean boolean12 = .HasComponent<ProjectM.EntityOwner>(entity) //(Entity entity)

		            if (boolean12 == False)
                        goto INSN_180809178
                    endif

		            Unity.Entities.EntityManager entityManager17 = .EntityManager

		            ProjectM.EntityOwner componentData7 = .GetComponentData<ProjectM.EntityOwner>(entity) //(Entity entity)

		            [instruction error - managed method being called is null]
		            System.Int64 local104 = 2

		            INSN_180809178:
		            ulong local105 = 0

		            Unity.Entities.EntityManager entityManager18 = .EntityManager

		            System.Boolean boolean13 = .HasComponent<ProjectM.SpawnLocationSelector>(entity) //(Entity entity)

		            if (boolean13 == False)
                        goto INSN_1808093FE
                    endif

		            Unity.Entities.EntityManager entityManager19 = .EntityManager

		            System.Boolean boolean14 = EntityManagerExtensions.TryGetComponentData<ProjectM.EditableTileModel>()

		            if (boolean14 == False)
                        goto INSN_1808091F3
                    endif

		            INSN_1808091F3:
		            System.Int64 local112 = 1

		            Unity.Entities.EntityManager entityManager20 = .EntityManager

		            System.Boolean boolean15 = ProjectM.UI.MapMenuMapper.MapIconTargetIsInUserRespawnPointOwnerBuffer()

		            if (boolean15 != False)
                        goto INSN_1808093FE
                    endif

		            Unity.Entities.EntityManager entityManager21 = entityManager20.EntityManager

		            ProjectM.SpawnLocationSelector componentData8 = .GetComponentData<ProjectM.SpawnLocationSelector>(entity) //(Entity entity)
		            ProjectM.Network.SpawnLocationType local121 = componentData8.LocationType
		            ProjectM.Network.SpawnLocationType local122 = componentData8.LocationType

		            if (componentData8 == 0)
                        goto INSN_18080933E
                    endif

		            if (componentData8 == 0)
                        goto INSN_18080958E
                    endif

		            if (componentData8 == 0)
                        goto INSN_18080958E
                    endif

		            if (local122 != 1)
                        goto INSN_1808093FE
                    endif

		            Unity.Entities.EntityManager entityManager22 = .EntityManager
		            System.Boolean _Initialized = this.serverDebugSettings._Initialized

		            System.Boolean isWaypointUnlocked = ProjectM.WaypointUtility.IsWaypointUnlocked()

		            if (isWaypointUnlocked == False)
                        goto INSN_180808CF1
                    endif

		            INSN_18080933E:

		            Unity.Entities.EntityManager entityManager23 = .EntityManager

		            ProjectM.Network.NetworkId componentData9 = .GetComponentData<ProjectM.Network.NetworkId>(entity) //(Entity entity)

		            [instruction error - managed method being called is null]

		            if (componentData9 == 0)
                        goto INSN_1808093FE
                    endif

		            if (this.localPlayerExists != local7)
                        goto INSN_1808093FE
                    endif
		            //UNKNOWN CLASS OFFSET READ HERE
		              = componentData9.

		            INSN_1808093FE:

		            System.Boolean boolean16 = componentData9.TryGetSyncedEntity()

		            if (boolean16 == False)
                        goto INSN_18080960F
                    endif
		            ulong local140 = 0

		            Unity.Entities.EntityManager entityManager24 = .EntityManager

		            System.Boolean boolean17 = .HasComponent<ProjectM.PlayerDeathContainer>(local140) //(Entity entity)
		            System.Int64 local143 = 1
		            ulong local144 = 0

		            Unity.Entities.EntityManager entityManager25 = .EntityManager

		            System.Boolean boolean18 = .HasComponent<ProjectM.DestroyAfterDuration>(local144) //(Entity entity)

		            if (boolean18 == False)
                        goto INSN_180809613
                    endif
		             += 264

		            System.Boolean boolean19 = .HasSingleton()

		            if (boolean19 == False)
                        goto INSN_180809613
                    endif

		            Unity.Entities.EntityManager entityManager26 = .EntityManager

		            ProjectM.DestroyAfterDuration componentData10 = .GetComponentData<ProjectM.DestroyAfterDuration>()
		             += 264

		            T singleton = .GetSingleton()

		            if (constant226 <= 0)
                        goto INSN_180809613
                    endif

		            INSN_18080958E:

		            Unity.Entities.EntityManager entityManager27 = .EntityManager

		            System.Boolean boolean20 = ProjectM.UI.MapMenuMapper.MapIconTargetIsInUserRespawnPointOwnerBuffer()

		            if (boolean20 == False)
                        goto INSN_180808CF1
                    endif
		              = local143.

		            INSN_18080960F:

		            INSN_180809613:
		            ulong local163 = 0

		            if (local112 == 0)
                        goto INSN_180808CF1
                    endif

		            if (local163 == 0)
                        goto INSN_1808097FC
                    endif
		            //UNKNOWN CLASS OFFSET READ HERE

		            System.Boolean isEmpty = local163.IsEmpty

		            if (isEmpty != False)
                        goto INSN_18080971D
                    endif
		            //UNKNOWN CLASS OFFSET READ HERE
		            System.Int64 local166 = 2
		              = isEmpty.
		            StunLocalization.LocalizedKeyValue[] local167 = new StunLocalization.LocalizedKeyValue[2]

		            StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		            local167[0] = constant257
		            local167[0] = local172
		            local167[0] = local173
		            local167[0] = local174

		            StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()

		            INSN_18080971D:
		            System.Int64 local177 = 1
		              = localizedKeyValue2.
		            StunLocalization.LocalizedKeyValue[] local178 = new StunLocalization.LocalizedKeyValue[1]

		            StunLocalization.LocalizedKeyValue localizedKeyValue3 = StunLocalization.LocalizedKeyValue.Create()
		            local178[0] = constant268
		            local178[0] = local182
		            local178[0] = local183
		            local178[0] = local184

		            System.Boolean boolean21 = .Set()

		            Unity.Collections.FixedString64 fixedString642 = Unity.Collections.FixedString64.op_Implicit()
		              = fixedString642.

		            INSN_1808097FC:

		            System.Boolean boolean22 = .HasComponent(local7) //(Entity entity)

		            if (boolean22 == False)
                        goto INSN_18080992B
                    endif
		             += 264

		            System.Boolean boolean23 = .HasSingleton()

		            if (boolean23 == False)
                        goto INSN_18080992B
                    endif
		             += 264

		            T singleton2 = .GetSingleton()

		            T item = .Item
		            ulong local196 = 0

		            System.Boolean boolean24 = .CanBuild()
		            System.Boolean local198 = boolean24 == False

		            Unity.Entities.EntityManager entityManager28 = .EntityManager

		            System.Boolean boolean25 = EntityManagerExtensions.TryGetComponentData<ProjectM.Pylonstation>(entityManager28, local7, local196) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean25 == False)
                        goto INSN_18080992D
                    endif
		            ulong local202 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (boolean25 == False)
                        goto INSN_18080991A
                    endif
		            System.Int64 local204 = 1

		            INSN_18080991A:
		            local204 += 1

		            INSN_18080992B:

		            INSN_18080992D:
		              = local204.
		            System.Single single = this.worldToAnchoredSpace.m03

		            UnityEngine.Vector3 anchoredPosition = ProjectM.MapUtils.GetAnchoredPosition()
		            System.Single single2 = anchoredPosition.z
		              = boolean25.
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE
		            single2.m_value = constant294
		            //UNKNOWN CLASS OFFSET READ HERE
		            single2. = single
		            //UNKNOWN CLASS OFFSET READ HERE
		            single2. = constant294
		            single2. = single
		            //UNKNOWN CLASS OFFSET READ HERE
		            single2. = constant294
		            //UNKNOWN CLASS OFFSET READ HERE
		            single2. = single
		            //UNKNOWN CLASS OFFSET READ HERE
		            single2. = constant294
		            //UNKNOWN CLASS OFFSET READ HERE
		            single2. = constant294
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE
		            single2. = single
		            single2. = constant294
		            single2. = constant297



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void ReadFromDisplayClass(ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_2 displayClass)
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 cS$<>8__locals2 = displayClass.CS$<>8__locals2
		ProjectM.UI.MapMenuMapper <>4__this = cS$<>8__locals2.<>4__this
		this.<>4__this = <>4__this
		ProjectM.ManagedDataRegistry managedDataRegistry = displayClass.managedDataRegistry
		this.managedDataRegistry = managedDataRegistry
		ProjectM.Terrain.TerrainManager terrainManager = displayClass.terrainManager
		this.terrainManager = terrainManager
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 cS$<>8__locals22 = displayClass.CS$<>8__locals2
		ProjectM.Terrain.WorldZone playerZoneType = cS$<>8__locals22.playerZoneType
		this.playerZoneType = playerZoneType
		System.Boolean localPlayerExists = cS$<>8__locals22.localPlayerExists
		this.localPlayerExists = localPlayerExists
		Unity.Entities.Entity localPlayerEntity = cS$<>8__locals22.localPlayerEntity
		this.localPlayerEntity = localPlayerEntity
		  = displayClass.
		this. = localPlayerEntity
		System.Single visionRange = displayClass.visionRange
		this.visionRange = visionRange
		this.teamChecker = 
		this.teamChecker = 
		this.teamChecker = 
		this.teamChecker = 
		this.teamChecker = 
		this.teamChecker = 
		this.teamChecker = 
		this.teamChecker = 

		if (cS$<>8__locals22 == 0)
		    ProjectM.Team localPlayerTeam = displayClass.localPlayerTeam
		      = displayClass.
		    this.localPlayerTeam = localPlayerTeam
		    ProjectM.UI.TextFilterer filterer = displayClass.filterer
		    this.filterer = filterer
		    this. = constant9
		    ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 cS$<>8__locals23 = displayClass.CS$<>8__locals2
		    ProjectM.SyncedServerDebugSettings serverDebugSettings = displayClass.serverDebugSettings
		    Unity.Entities.Entity localUserEntity = cS$<>8__locals23.localUserEntity
		    System.Boolean allWaypointsUnlocked = displayClass.serverDebugSettings.AllWaypointsUnlocked
		    this.localUserEntity = localUserEntity
		    System.Boolean everyoneIsAdmin = displayClass.serverDebugSettings.EveryoneIsAdmin
		    this.serverDebugSettings = serverDebugSettings
		    UnityEngine.Matrix4x4 worldToAnchoredSpace = cS$<>8__locals23.worldToAnchoredSpace
		    this.serverDebugSettings.AllWaypointsUnlocked = allWaypointsUnlocked
		    this.serverDebugSettings.EveryoneIsAdmin = everyoneIsAdmin
		    System.Boolean _Initialized = displayClass.serverDebugSettings._Initialized
		    System.Single single = cS$<>8__locals23.worldToAnchoredSpace.m01
		    this.serverDebugSettings._Initialized = _Initialized
		    ProjectM.Network.NetworkId recommendedCryptSpawn = cS$<>8__locals23.recommendedCryptSpawn
		    this.worldToAnchoredSpace = worldToAnchoredSpace
		    this.recommendedCryptSpawn = recommendedCryptSpawn
		    System.Single single2 = cS$<>8__locals23.worldToAnchoredSpace.m02
		    this.worldToAnchoredSpace.m01 = single
		    System.Single single3 = cS$<>8__locals23.worldToAnchoredSpace.m03
		    this.worldToAnchoredSpace.m02 = single2
		    Unity.Collections.NativeList`1<ProjectM.UI.MapIconRenderData> mapIconRenderData = displayClass.mapIconRenderData
		    this.worldToAnchoredSpace.m03 = single3
		    this.mapIconRenderData = mapIconRenderData
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void WriteToDisplayClass(ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_2 displayClass)
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 cS$<>8__locals2 = displayClass.CS$<>8__locals2
		cS$<>8__locals2.<>4__this = constant2
		ProjectM.ManagedDataRegistry managedDataRegistry = this.managedDataRegistry
		displayClass.managedDataRegistry = managedDataRegistry
		ProjectM.Terrain.TerrainManager terrainManager = this.terrainManager
		displayClass.terrainManager = terrainManager
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 cS$<>8__locals22 = displayClass.CS$<>8__locals2
		ProjectM.Terrain.WorldZone playerZoneType = this.playerZoneType
		cS$<>8__locals22.playerZoneType = playerZoneType
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 cS$<>8__locals23 = displayClass.CS$<>8__locals2
		System.Boolean localPlayerExists = this.localPlayerExists
		cS$<>8__locals23.localPlayerExists = localPlayerExists
		ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 cS$<>8__locals24 = displayClass.CS$<>8__locals2
		Unity.Entities.Entity localPlayerEntity = this.localPlayerEntity
		cS$<>8__locals24.localPlayerEntity = localPlayerEntity
		  = this.
		displayClass. = localPlayerEntity
		System.Single visionRange = this.visionRange
		displayClass.visionRange = visionRange
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		displayClass.teamChecker = 
		displayClass.teamChecker = 

		if (cS$<>8__locals24 == 0)
		    ProjectM.Team localPlayerTeam = this.localPlayerTeam
		      = this.
		    displayClass.localPlayerTeam = localPlayerTeam
		    ProjectM.UI.TextFilterer filterer = this.filterer
		    displayClass.filterer = filterer
		    displayClass. = constant13
		    ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 cS$<>8__locals25 = displayClass.CS$<>8__locals2
		    Unity.Entities.Entity localUserEntity = this.localUserEntity
		    ProjectM.SyncedServerDebugSettings serverDebugSettings = this.serverDebugSettings
		    cS$<>8__locals25.localUserEntity = localUserEntity
		    System.Boolean everyoneIsAdmin = this.serverDebugSettings.EveryoneIsAdmin
		    System.Boolean allWaypointsUnlocked = this.serverDebugSettings.AllWaypointsUnlocked
		    ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 cS$<>8__locals26 = displayClass.CS$<>8__locals2
		    displayClass.serverDebugSettings = serverDebugSettings
		    displayClass.serverDebugSettings.AllWaypointsUnlocked = allWaypointsUnlocked
		    displayClass.serverDebugSettings.EveryoneIsAdmin = everyoneIsAdmin
		    System.Boolean _Initialized = this.serverDebugSettings._Initialized
		    displayClass.serverDebugSettings._Initialized = _Initialized
		    ProjectM.Network.NetworkId recommendedCryptSpawn = this.recommendedCryptSpawn
		    cS$<>8__locals26.recommendedCryptSpawn = recommendedCryptSpawn
		    ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_0 cS$<>8__locals27 = displayClass.CS$<>8__locals2
		    UnityEngine.Matrix4x4 worldToAnchoredSpace = this.worldToAnchoredSpace
		    System.Single single = this.worldToAnchoredSpace.m01
		    cS$<>8__locals27.worldToAnchoredSpace = worldToAnchoredSpace
		    System.Single single2 = this.worldToAnchoredSpace.m02
		    cS$<>8__locals27.worldToAnchoredSpace.m01 = single
		    System.Single single3 = this.worldToAnchoredSpace.m03
		    cS$<>8__locals27.worldToAnchoredSpace.m02 = single2
		    Unity.Collections.NativeList`1<ProjectM.UI.MapIconRenderData> mapIconRenderData = this.mapIconRenderData
		    cS$<>8__locals27.worldToAnchoredSpace.m03 = single3
		    displayClass.mapIconRenderData = mapIconRenderData
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob5/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob5/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.PrefabGUID prefabGUID = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    ProjectM.MapIconData mapIconData = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void ScheduleTimeInitialize(ProjectM.UI.MapMenuMapper componentSystem, ProjectM.UI.MapMenuMapper/<>c__DisplayClass46_2 displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MapMenuMapper componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass46_2 displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleHeart> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleHeart>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_CastleHeart_0 = constant10
		this._ComponentDataFromEntity_CastleHeart_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob5
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob5 <>c__DisplayClass_OnUpdate_LambdaJob5 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob5>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.MapMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob5>()
		return


