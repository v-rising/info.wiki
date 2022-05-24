Type: <>c__DisplayClass_SendChatMessageOnMemberConnectionChanged


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_SendChatMessageOnMemberConnectionChanged
	System.Void OriginalLambdaBody(ProjectM.UserConnectionChangedEvent& evt)
		ulong local2 = 0

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		T item2 = .Item
		  = .

		if (evt.Type == 0)
		      = this.
		else
		      = this.
		endif
        
		ulong local5 = 0
		System.Int32 1 = 1
		StunLocalization.LocalizedKeyValue[] local6 = new StunLocalization.LocalizedKeyValue[0]

		System.String string = .ToString()

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		local6[0] = constant25
		local6[0] = local12
		local6[0] = local13
		local6[0] = local14

		System.Boolean boolean = .Set()

		..ctor(2) //(Allocator allocator)

		.GetAlliedUsers()
		ulong local19 = 0

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_1821E93F2
        endif

		Unity.Entities.Entity item3 = .Item

		[instruction error - managed method being called is null]

		if (item3 != 0)
            goto INSN_1821E93D7
        endif

		Unity.Entities.Entity item4 = .Item

		T item5 = .Item
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		EntityCommandBufferSafe commandBuffer = this.commandBuffer

		ProjectM.ServerChatUtils.SendSystemMessageToClient()

		INSN_1821E93D7:
		local19 += 1

		System.Int32 length2 = .Length

		INSN_1821E93F2:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_SendChatMessageOnMemberConnectionChanged
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Clan.ClanSystem_Server/<>c__DisplayClass16_0& displayClass)
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this.clanSettings = 
		this. = 
		this. = 
		this. = 
		this.teamChecker = 
		this.teamChecker = 
		this.teamChecker = 
		this.teamChecker = 
		this.teamChecker = 
		this.teamChecker = 
		this.teamChecker = 
		this.teamChecker = 
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_SendChatMessageOnMemberConnectionChanged
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Clan.ClanSystem_Server/<>c__DisplayClass16_0& displayClass)
		  = this.
		displayClass.clanSettings = constant2
		  = this.
		displayClass.clanSettings = 
		  = this.
		displayClass.clanSettings = constant2
		  = this.
		displayClass.clanSettings = 
		  = this.
		displayClass.clanSettings = constant2
		  = this.
		displayClass.clanSettings = 
		  = this.
		displayClass.clanSettings = constant2
		displayClass.clanSettings = 
		  = this.
		displayClass.clanSettings = constant3
		  = this.
		displayClass.clanSettings = 
		  = this.
		displayClass.clanSettings = constant3
		displayClass.clanSettings = 
		displayClass.teamChecker = constant3
		displayClass.teamChecker = 
		displayClass.teamChecker = constant3
		displayClass.teamChecker = 
		displayClass.teamChecker = constant3
		displayClass.teamChecker = 
		displayClass.teamChecker = constant3
		displayClass.teamChecker = 
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_SendChatMessageOnMemberConnectionChanged
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_SendChatMessageOnMemberConnectionChanged
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_SendChatMessageOnMemberConnectionChanged/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.UserConnectionChangedEvent userConnectionChangedEvent = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(userConnectionChangedEvent) //(UserConnectionChangedEvent& evt)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_SendChatMessageOnMemberConnectionChanged
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Clan.ClanSystem_Server componentSystem, ProjectM.Gameplay.Clan.ClanSystem_Server/<>c__DisplayClass16_0& displayClass)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass16_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.User>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_User_0 = constant18
		this._ComponentDataFromEntity_User_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Team_1 = constant21
		this._ComponentDataFromEntity_Team_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_SendChatMessageOnMemberConnectionChanged
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_SendChatMessageOnMemberConnectionChanged <>c__DisplayClass_SendChatMessageOnMemberConnectionChanged = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_SendChatMessageOnMemberConnectionChanged>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_SendChatMessageOnMemberConnectionChanged>()
		return


