Type: <>c__DisplayClass_OnUpdate_LambdaJob7


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob7
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.ClanEvents_Client/Kick_Request& kickRequest, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local4 = 0
		ulong local5 = 0

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)
		    ProjectM.Gameplay.Clan.ClanSystem_Server <>4__this = this.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean boolean2 = <>4__this.HasComponent<ProjectM.Network.User>()

		    if (boolean2 != False)
		        ProjectM.Gameplay.Clan.ClanSystem_Server <>4__this2 = this.<>4__this
		        ulong local13 = 0

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        System.Boolean boolean3 = <>4__this2.HasComponent<ProjectM.Network.User>(local13) //(Entity entity)

		        if (boolean3 != False)
		            ProjectM.Gameplay.Clan.ClanSystem_Server <>4__this3 = this.<>4__this

		            System.Boolean isInSameClan = <>4__this3.IsInSameClan()

		            if (isInSameClan != False)
		                ProjectM.Gameplay.Clan.ClanSystem_Server <>4__this4 = this.<>4__this

		                System.Boolean boolean4 = <>4__this4.Outranks()

		                if (boolean4 != False)

		                    ProjectM.Network.User item = <>4__this4.Item
		                    System.Int32 version = item.LocalCharacter._Entity.Version

		                    System.Boolean boolean5 = .TryGetClanEntity()

		                    if (boolean5 != False)
		                        System.Int32 2 = 2

		                        ..ctor(2) //(Allocator allocator)

		                        .GetAlliedUsers()

		                        .LeaveClan(local5, local4) //(Entity clanEntity, Entity source)

		                        System.Int32 length = .Length

		                        if (length > 0)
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
		                            local5 += 1

		                            System.Int32 length2 = .Length
		                        endif
                                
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

		                        T item5 = .Item
		                        StunLocalization.LocalizationKey kickedMessage = this.clanSettings.KickedMessage
		                          = .
		                          = .
		                          = .
		                          = .
		                          = .
		                          = .
		                          = .
		                        ulong local42 = 0

		                        [instruction error - managed method being called is null]
		                        EntityCommandBufferSafe commandBuffer3 = this.commandBuffer

		                        ProjectM.ServerChatUtils.SendSystemMessageToClient()
		                    endif
                            
		                endif
                        
		                return
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob7
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Clan.ClanSystem_Server/<>c__DisplayClass16_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = displayClass.networkIdToEntityMap
		this.networkIdToEntityMap = networkIdToEntityMap
		this.<>4__this = constant1
		this.teamChecker = networkIdToEntityMap
		this.teamChecker = 
		this.teamChecker = networkIdToEntityMap
		this.teamChecker = 
		this.teamChecker = networkIdToEntityMap
		this.teamChecker = 
		this.teamChecker = networkIdToEntityMap
		this.teamChecker = 
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		this.clanSettings = commandBuffer
		this.clanSettings = 
		this.clanSettings = commandBuffer
		this.clanSettings = 
		this.clanSettings = commandBuffer
		this.clanSettings = 
		this.clanSettings = commandBuffer
		this.clanSettings = 
		this.clanSettings = commandBuffer
		this.clanSettings = 
		this.clanSettings = commandBuffer
		this.clanSettings = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob7
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Clan.ClanSystem_Server/<>c__DisplayClass16_0& displayClass)
		displayClass.networkIdToEntityMap = constant1
		ProjectM.Gameplay.Clan.ClanSystem_Server <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		displayClass.teamChecker = constant1
		displayClass.teamChecker = 
		displayClass.teamChecker = constant1
		displayClass.teamChecker = 
		displayClass.teamChecker = constant1
		displayClass.teamChecker = 
		displayClass.teamChecker = constant1
		displayClass.teamChecker = 
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		displayClass.clanSettings = commandBuffer
		displayClass.clanSettings = 
		displayClass.clanSettings = commandBuffer
		displayClass.clanSettings = 
		displayClass.clanSettings = commandBuffer
		displayClass.clanSettings = 
		displayClass.clanSettings = commandBuffer
		displayClass.clanSettings = 
		displayClass.clanSettings = commandBuffer
		displayClass.clanSettings = 
		displayClass.clanSettings = commandBuffer
		displayClass.clanSettings = 
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob7
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime3 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob7
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob7/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.ClanEvents_Client/Kick_Request kick_Request = .For(local5) //(Int32 i)

		    ProjectM.Network.FromCharacter fromCharacter = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob7
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Clan.ClanSystem_Server componentSystem, ProjectM.Gameplay.Clan.ClanSystem_Server/<>c__DisplayClass16_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ClanSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass16_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Team_0 = constant13
		this._ComponentDataFromEntity_Team_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Network.User>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_User_1 = constant15
		this._ComponentDataFromEntity_User_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob7
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob7 <>c__DisplayClass_OnUpdate_LambdaJob7 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob7>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob7>()
		return


