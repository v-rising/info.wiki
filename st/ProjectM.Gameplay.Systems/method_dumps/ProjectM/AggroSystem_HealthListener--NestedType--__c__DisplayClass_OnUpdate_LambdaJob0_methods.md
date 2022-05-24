Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem_HealthListener/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.StatChangeEvent& statChangeEvent)
		ulong local2 = 0

		if (statChangeEvent.StatType == local2)
		    System.Single change = statChangeEvent.Change
		    ulong local4 = 0

		    if (change <= local4)
		        Unity.Entities.Entity entity = statChangeEvent.Entity

		        System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		        if (boolean != False)
		            Unity.Entities.Entity source = statChangeEvent.Source

		            System.Boolean boolean2 = .HasComponent(source) //(Entity entity)

		            if (boolean2 != False)
		                Unity.Entities.Entity source2 = statChangeEvent.Source

		                ProjectM.EntityOwner item = .Item

		                [instruction error - managed method being called is null]

		                if (item == 0)

		                    System.Boolean boolean3 = .HasComponent()

		                    if (boolean3 != False)

		                        T item2 = .Item
		                          = .

		                        System.Boolean boolean4 = ProjectM.ModifiableBool.op_Implicit()

		                        if (boolean4 != False)
                                    goto INSN_1806A6DAE
                                endif
		                    endif
                            

		                    System.Boolean boolean5 = .HasComponent()

		                    if (boolean5 == False)
                                goto INSN_1806A7129
                            endif

		                    ProjectM.EntityOwner item3 = .Item

		                    System.Boolean boolean6 = .HasComponent()

		                    if (boolean6 == False)
                                goto INSN_1806A7129
                            endif

		                    [instruction error - managed method being called is null]

		                    if (boolean6 == False)
                                goto INSN_1806A7129
                            endif

		                    System.Boolean boolean7 = .HasComponent()

		                    if (boolean7 == False)
                                goto INSN_1806A7129
                            endif

		                    T item4 = .Item
		                      = .

		                    System.Boolean boolean8 = ProjectM.ModifiableBool.op_Implicit()

		                    if (boolean8 == False)
                                goto INSN_1806A7129
                            endif

		                    INSN_1806A6DAE:

		                    System.Boolean boolean9 = .HasComponent()

		                    if (boolean9 == False)
                                goto INSN_1806A7129
                            endif

		                    System.Boolean boolean10 = .HasComponent(entity) //(Entity entity)

		                    if (boolean10 == False)
                                goto INSN_1806A7129
                            endif

		                    T item5 = .Item
		                      = .

		                    [instruction error - managed method being called is null]

		                    ProjectM.Faction item6 = this.Item

		                    T item7 = .Item
		                      = .

		                    [instruction error - managed method being called is null]

		                    ProjectM.Faction item8 = this.Item

		                    T item9 = .Item
		                      = .

		                    T item10 = .Item
		                      = .

		                    System.Boolean boolean11 = ProjectM.TeamCheckerFunctions`1.HasUnitRelation()

		                    if (boolean11 != False)
                                goto INSN_1806A7119
                            endif

		                    Unity.Entities.DynamicBuffer`1<T> item11 = .Item

		                    T item12 = .Item
		                      = .
		                      = .
		                      = .
		                      = .

		                    System.Boolean boolean12 = ProjectM.AggroUtility.Contains()

		                    if (boolean12 != False)
                                goto INSN_1806A7038
                            endif
		                    ulong local48 = 0

		                    System.Int32 int32 = ProjectM.AggroUtility.AddAssumeNew()

		                    .set_Item(entity, local48) //(Entity entity, T value)

		                    INSN_1806A7038:

		                    T item13 = .Item
		                      = .

		                    [instruction error - managed method being called is null]

		                    Unity.Entities.DynamicBuffer`1<T> item14 = .Item

		                    .Insert()

		                    INSN_1806A7119:
		                endif
                        
		            endif
                    
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem_HealthListener/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.AggroSystem_HealthListener/<>c__DisplayClass3_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.Faction> factionLookupMap = displayClass.factionLookupMap
		this.factionLookupMap = factionLookupMap
		this.teamChecker = factionLookupMap
		this.teamChecker = 
		this.teamChecker = factionLookupMap
		this.teamChecker = 
		this.teamChecker = factionLookupMap
		this.teamChecker = 
		this.teamChecker = factionLookupMap
		this.teamChecker = 
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem_HealthListener/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.AggroSystem_HealthListener/<>c__DisplayClass3_0& displayClass)
		displayClass.factionLookupMap = constant1
		displayClass.teamChecker = constant1
		displayClass.teamChecker = 
		displayClass.teamChecker = constant1
		displayClass.teamChecker = 
		displayClass.teamChecker = constant1
		displayClass.teamChecker = 
		displayClass.teamChecker = constant1
		displayClass.teamChecker = 
		System.Double serverTime = this.serverTime
		displayClass.serverTime = serverTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem_HealthListener/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.AggroSystem_HealthListener/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem_HealthListener/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AggroSystem_HealthListener/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.StatChangeEvent statChangeEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem_HealthListener/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.AggroSystem_HealthListener componentSystem, ProjectM.AggroSystem_HealthListener/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AggroSystem_HealthListener componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AggroConsumer> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AggroConsumer>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_AggroConsumer_0 = constant19
		this._ComponentDataFromEntity_AggroConsumer_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.EntityOwner>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_EntityOwner_1 = constant23
		this._ComponentDataFromEntity_EntityOwner_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Aggroable> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Aggroable>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Aggroable_2 = constant27
		this._ComponentDataFromEntity_Aggroable_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlayerCharacter> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.PlayerCharacter>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_PlayerCharacter_3 = constant31
		this._ComponentDataFromEntity_PlayerCharacter_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.FactionReference> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.FactionReference>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_FactionReference_4 = constant35
		this._ComponentDataFromEntity_FactionReference_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_Team_5 = constant38
		this._ComponentDataFromEntity_Team_5.m_Cache = m_Cache6

		Unity.Entities.BufferFromEntity`1<ProjectM.AggroBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.AggroBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_AggroBuffer_6 = constant42
		this. = m_Cache6

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.Health>()
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache
		this._ComponentDataFromEntity_Health_7 = constant45
		this._ComponentDataFromEntity_Health_7.m_Cache = m_Cache7

		Unity.Entities.BufferFromEntity`1<ProjectM.AggroDamageHistoryBufferElement> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.AggroDamageHistoryBufferElement>()
		this._BufferFromEntity_AggroDamageHistoryBufferElement_8 = constant46
		  = bufferFromEntity2.
		this. = m_Cache7
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem_HealthListener/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AggroSystem_HealthListener/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000020$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AggroSystem_HealthListener/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AggroSystem_HealthListener/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AggroSystem_HealthListener/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AggroSystem_HealthListener/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


