Type: <>c__DisplayClass_OnUpdate_LambdaJob5


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.ClanEvents_Client/LeaveClan& leaveClanRequest, ProjectM.Network.FromCharacter& fromCharacter)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local6 = 0
		ulong local7 = 0

		T item = .Item
		  = .

		System.Boolean isInClan = this.IsInClan()

		if (isInClan != False)

		    System.Boolean boolean = .TryGetValue()

		    if (boolean != False)
                goto INSN_180ABA63A
            endif
		    System.Int32 3 = 3
		else
		endif
        

		INSN_180ABA63A:

		System.Boolean boolean2 = .HasComponent(local7) //(Entity entity)

		if (boolean2 != False)
            goto INSN_180ABA661
        endif

		INSN_180ABA661:

		if (3 != 1)
            goto INSN_180ABA9D9
        endif

		..ctor(local7) //(Allocator allocator)

		this.GetAlliedUsers()

		this.LeaveClan()

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_180ABA7D5
        endif
		EntityCommandBufferSafe commandBuffer = this.commandBuffer

		Unity.Entities.Entity item2 = .Item

		T item3 = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ClanEvents_Server/ClanModifiedEvent>()
		local7 += 1

		System.Int32 length2 = .Length

		INSN_180ABA7D5:
		EntityCommandBufferSafe commandBuffer2 = this.commandBuffer

		T item4 = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		Unity.Entities.Entity entity2 = NetworkEvents.SendEvent<ProjectM.Network.ClanEvents_Server/ClanModifiedEvent>()

		ProjectM.ClanRole item5 = .Item

		if (item5 != 2)
            goto INSN_180ABA9D9
        endif

		System.Int32 length3 = .Length

		if (length3 <= 1)
            goto INSN_180ABA9D9
        endif
		ulong local41 = 0

		[instruction error - managed method being called is null]

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_180ABA972
        endif

		Unity.Entities.Entity current = .Current

		[instruction error - managed method being called is null]

		if (current != 0)
            goto INSN_180ABA910
        endif

		ProjectM.ClanRole item6 = .Item
		ProjectM.ClanRoleEnum local48 = item6.Value

		INSN_180ABA972:

		.Dispose()

		if (local49 != 0)
            goto INSN_180ABAAB9
        endif
		System.Int32 2 = 2

		ProjectM.Gameplay.Clan.ClanSystem_Server.SetClanRole()

		INSN_180ABA9D9:

		T item7 = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		Unity.Entities.Entity entity3 = NetworkEvents.SendEvent<ProjectM.Network.ClanEvents_Server/LeaveClanResultResponse>()
		return

		INSN_180ABAAB9:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Clan.ClanSystem_Server/<>c__DisplayClass16_0& displayClass)
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = displayClass.networkIdToEntityMap
		this.networkIdToEntityMap = networkIdToEntityMap
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Clan.ClanSystem_Server/<>c__DisplayClass16_0& displayClass)
		  = this.
		displayClass.teamChecker = constant2
		  = this.
		displayClass.teamChecker = 
		  = this.
		displayClass.teamChecker = constant2
		  = this.
		displayClass.teamChecker = 
		  = this.
		displayClass.teamChecker = constant2
		  = this.
		displayClass.teamChecker = 
		  = this.
		displayClass.teamChecker = constant2
		displayClass.teamChecker = 
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = this.networkIdToEntityMap
		displayClass.networkIdToEntityMap = networkIdToEntityMap
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime3 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob5/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.ClanEvents_Client/LeaveClan leaveClan = .For(local5) //(Int32 i)

		    ProjectM.Network.FromCharacter fromCharacter = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob5
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Clan.ClanSystem_Server componentSystem, ProjectM.Gameplay.Clan.ClanSystem_Server/<>c__DisplayClass16_0& displayClass)

		if (constant1 == 0)
		endif
        

		.ScheduleTimeInitialize(componentSystem) //(ClanSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass16_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Team_0 = constant15
		this._ComponentDataFromEntity_Team_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ClanTeam> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.ClanTeam>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_ClanTeam_1 = constant19
		this._ComponentDataFromEntity_ClanTeam_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Network.User>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_User_2 = constant23
		this._ComponentDataFromEntity_User_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ClanRole> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.ClanRole>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_ClanRole_3 = constant25
		this._ComponentDataFromEntity_ClanRole_3.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob5
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob5/ProjectM.Gameplay.Clan.RunWithoutJobSystem_000001B7$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob5
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob5 <>c__DisplayClass_OnUpdate_LambdaJob5 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob5>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob5>()
		return


