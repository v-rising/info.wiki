Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.AlertAlliesOnDeathSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.DeathEvent& deathEvent)
		ulong local2 = 0

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    ProjectM.MiscAiGameplayData item = .Item

		    if (item != 0)

		        System.Boolean boolean2 = .HasComponent()

		        if (boolean2 != False)

		            T item2 = .Item
		              = .

		            [instruction error - managed method being called is null]

		            ProjectM.Faction item3 = this.Item

		            System.Boolean boolean3 = .HasComponent()

		            if (boolean3 != False)

		                T item4 = .Item
		                  = .

		                T item5 = .Item
		                  = .

		                System.Boolean boolean4 = .HasComponent()

		                if (boolean4 != False)
		                    Unity.Entities.Entity killer = deathEvent.Killer

		                    System.Boolean boolean5 = .HasComponent(killer) //(Entity entity)

		                    if (boolean5 != False)

		                        T item6 = .Item
		                          = .

		                        System.Boolean boolean6 = ProjectM.ModifiableBool.op_Implicit()

		                        if (boolean6 != False)

		                            Unity.Entities.DynamicBuffer`1<T> item7 = local18.Item

		                            System.Int32 int32 = ProjectM.AggroUtility.Add()

		                            T item8 = local18.Item
		                              = .

		                            if (this.timeOfDay == 2)
		                            else
		                            endif
                                    

		                            T item9 = local18.Item

		                            [instruction error - managed method being called is null]

		                            Unity.Collections.NativeList`1<ProjectM.CastResult> nativeList = .OverlappingCircle()
		                            ulong local32 = 0

		                            System.Int32 length = .Length

		                            if (length <= 0)
                                        goto INSN_180754436
                                    endif

		                            T item10 = .Item

		                            [instruction error - managed method being called is null]

		                            if (item10 != 0)
                                        goto INSN_180754411
                                    endif

		                            System.Boolean boolean7 = .HasComponent()

		                            if (boolean7 == False)
                                        goto INSN_180754411
                                    endif

		                            Unity.Entities.DynamicBuffer`1<T> item11 = .Item

		                            System.Int32 length2 = .Length

		                            System.Boolean boolean8 = .HasComponent()

		                            if (boolean8 == False)
                                        goto INSN_180754411
                                    endif

		                            ProjectM.FactionReference item12 = .Item
		                              = item12.

		                            [instruction error - managed method being called is null]
		                            ProjectM.ModifiablePrefabGUID local43 = item12.FactionGuid

		                            ProjectM.Faction item13 = this.Item

		                            System.Boolean boolean9 = .HasComponent()

		                            if (boolean9 == False)
                                        goto INSN_1807543E5
                                    endif

		                            ProjectM.Team item14 = .Item
		                              = item14.

		                            System.Boolean boolean10 = ProjectM.TeamCheckerFunctions`1.HasUnitRelation()

		                            if (boolean10 == False)
                                        goto INSN_180754411
                                    endif

		                            T item15 = .Item
		                              = this.
		                              = this.
		                              = .

		                            System.Boolean boolean11 = ProjectM.LineOfSightUtility.LineOfSight()

		                            if (boolean11 == False)
                                        goto INSN_180754411
                                    endif
		                            Unity.Mathematics.Random random = this.random
		                            System.UInt32 local57 = random.state
		                            this.random = local57

		                            Unity.Entities.Entity entity = .CreateEntity()

		                            .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                            [instruction error - managed method being called is null]

		                            INSN_1807543E5:

		                            UnityEngine.Debug.LogWarning("[AlertAlliesOnDeathSystem] Tried alerting entity with faction but not team. This should never happen and is weird, we should not have to do this check.") //(Object message)

		                            INSN_180754411:
		                            local32 += 1

		                            System.Int32 length3 = .Length
		                        endif
                                
		                    endif
                            
		                endif
                        
		            endif
                    
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertAlliesOnDeathSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.AlertAlliesOnDeathSystem/<>c__DisplayClass10_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.Faction> factionLookupMap = displayClass.factionLookupMap
		ProjectM.TimeOfDay timeOfDay = displayClass.timeOfDay
		  = displayClass.
		this.timeOfDay = timeOfDay
		this.factionLookupMap = factionLookupMap
		ProjectM.CollisionDetection collision = displayClass.collision
		this.collision = collision
		Unity.Entities.BufferFromEntity`1<ProjectM.AggroBuffer> getAggroBuffer = displayClass.getAggroBuffer
		this.getAggroBuffer = getAggroBuffer
		this. = 
		this.teamChecker = getAggroBuffer
		this.teamChecker = 
		this.teamChecker = getAggroBuffer
		this.teamChecker = 
		this.teamChecker = getAggroBuffer
		this.teamChecker = 
		this.teamChecker = getAggroBuffer
		this.teamChecker = 
		ProjectM.Terrain.TerrainChunkLookup terrainChunks = displayClass.terrainChunks
		System.Double serverTime = displayClass.serverTime
		  = displayClass.
		this.serverTime = serverTime
		Unity.Mathematics.Random random = displayClass.random
		this.terrainChunks = terrainChunks
		this.random = random
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkLineOfSight> getChunkLineOfSight = displayClass.getChunkLineOfSight
		this.getChunkLineOfSight = getChunkLineOfSight
		this. = 
		  = displayClass.
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> getChunkGameplayHeights = displayClass.getChunkGameplayHeights
		this.getChunkGameplayHeights = getChunkGameplayHeights
		this. = 
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertAlliesOnDeathSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.AlertAlliesOnDeathSystem/<>c__DisplayClass10_0& displayClass)
		ProjectM.TimeOfDay timeOfDay = this.timeOfDay
		  = this.
		displayClass.timeOfDay = timeOfDay
		displayClass.factionLookupMap = constant1
		ProjectM.CollisionDetection collision = this.collision
		displayClass.collision = collision
		Unity.Entities.BufferFromEntity`1<ProjectM.AggroBuffer> getAggroBuffer = this.getAggroBuffer
		displayClass.getAggroBuffer = getAggroBuffer
		displayClass. = 
		displayClass.teamChecker = getAggroBuffer
		displayClass.teamChecker = 
		displayClass.teamChecker = getAggroBuffer
		displayClass.teamChecker = 
		displayClass.teamChecker = getAggroBuffer
		displayClass.teamChecker = 
		displayClass.teamChecker = getAggroBuffer
		displayClass.teamChecker = 
		ProjectM.Terrain.TerrainChunkLookup terrainChunks = this.terrainChunks
		System.Double serverTime = this.serverTime
		  = this.
		displayClass.serverTime = serverTime
		Unity.Mathematics.Random random = this.random
		displayClass.terrainChunks = terrainChunks
		displayClass.random = random
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkLineOfSight> getChunkLineOfSight = this.getChunkLineOfSight
		displayClass.getChunkLineOfSight = getChunkLineOfSight
		displayClass. = 
		  = this.
		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.ChunkGameplayHeights> getChunkGameplayHeights = this.getChunkGameplayHeights
		displayClass.getChunkGameplayHeights = getChunkGameplayHeights
		displayClass. = 
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertAlliesOnDeathSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.AlertAlliesOnDeathSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertAlliesOnDeathSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AlertAlliesOnDeathSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.DeathEvent deathEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertAlliesOnDeathSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.AlertAlliesOnDeathSystem componentSystem, ProjectM.AlertAlliesOnDeathSystem/<>c__DisplayClass10_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AlertAlliesOnDeathSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass10_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MiscAiGameplayData> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.MiscAiGameplayData>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_MiscAiGameplayData_0 = constant19
		this._ComponentDataFromEntity_MiscAiGameplayData_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.FactionReference> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.FactionReference>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_FactionReference_1 = constant23
		this._ComponentDataFromEntity_FactionReference_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Team_2 = constant27
		this._ComponentDataFromEntity_Team_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity4 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Translation_3 = constant31
		this._ComponentDataFromEntity_Translation_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.GainAlertByVicinity> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.GainAlertByVicinity>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_GainAlertByVicinity_4 = constant35
		this._ComponentDataFromEntity_GainAlertByVicinity_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Aggroable> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.Aggroable>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_Aggroable_5 = constant38
		this._ComponentDataFromEntity_Aggroable_5.m_Cache = m_Cache6

		Unity.Entities.BufferFromEntity`1<ProjectM.AggroBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.AggroBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_AggroBuffer_6 = constant42
		this. = m_Cache6

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AlertModifiers> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.AlertModifiers>()
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache
		this._ComponentDataFromEntity_AlertModifiers_7 = constant44
		this._ComponentDataFromEntity_AlertModifiers_7.m_Cache = m_Cache7
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertAlliesOnDeathSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AlertAlliesOnDeathSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_0000004C$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertAlliesOnDeathSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AlertAlliesOnDeathSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AlertAlliesOnDeathSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AlertAlliesOnDeathSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


