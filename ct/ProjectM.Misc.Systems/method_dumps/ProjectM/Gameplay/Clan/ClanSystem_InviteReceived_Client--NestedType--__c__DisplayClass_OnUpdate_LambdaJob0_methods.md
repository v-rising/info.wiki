Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_InviteReceived_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ClanInviteRequest& clanInviteRequest)
		ulong local3 = 0

		System.Boolean boolean = .TryGetSyncedEntity(entity) //(Entity& entity)

		if (boolean != False)

		    System.Boolean boolean2 = .TryGetSyncedEntity(local3) //(Entity& entity)

		    if (boolean2 != False)

		        System.Boolean boolean3 = .HasComponent(local3) //(Entity entity)

		        if (boolean3 != False)

		            T item = .Item
		            StunLocalization.LocalizationKey clanInviteReceivedKey = this.clanSettings.ClanInviteReceivedKey
		              = .
		              = .
		              = .
		              = .
		              = .
		            ulong local11 = 0
		            System.Int32 1 = 1
		            StunLocalization.LocalizedKeyValue[] local12 = new StunLocalization.LocalizedKeyValue[0]

		            System.String nameWithColor = ProjectM.ClientSystemChatUtils.GetNameWithColor()

		            StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		            local12[0] = constant24
		            local12[0] = local18
		            local12[0] = local19
		            local12[0] = local20

		            System.Boolean boolean4 = .Set(clanInviteReceivedKey, local12) //(LocalizationKey key, LocalizedKeyValue[] values)
		            EntityCommandBufferSafe commandBuffer = this.commandBuffer

		            ProjectM.ClientSystemChatUtils.AddLocalSystemMessage(commandBuffer, local11) //(EntityCommandBufferSafe commandBuffer, String message)

		            Engine.Console.StunConsole.Write(local11) //(String message)
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_InviteReceived_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Clan.ClanSystem_InviteReceived_Client/<>c__DisplayClass2_0& displayClass)
		System.Boolean gotInvite = displayClass.gotInvite
		this.gotInvite = gotInvite
		this.clanSettings = 
		this.clanSettings = 
		this.clanSettings = 
		this.clanSettings = 
		this.clanSettings = 
		this.clanSettings = 
		this.clanSettings = 
		this.clanSettings = 
		this.clanSettings = 
		this.clanSettings = 
		this.clanSettings = 
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.clanSettings = 
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_InviteReceived_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Clan.ClanSystem_InviteReceived_Client/<>c__DisplayClass2_0& displayClass)
		displayClass.gotInvite = constant1
		displayClass.clanSettings = 
		displayClass.clanSettings = 
		displayClass.clanSettings = 
		displayClass.clanSettings = 
		displayClass.clanSettings = 
		displayClass.clanSettings = 
		displayClass.clanSettings = 
		displayClass.clanSettings = 
		displayClass.clanSettings = 
		displayClass.clanSettings = 
		displayClass.clanSettings = 
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.clanSettings = 
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_InviteReceived_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_InviteReceived_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Clan.ClanSystem_InviteReceived_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.ClanInviteRequest clanInviteRequest = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_InviteReceived_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Clan.ClanSystem_InviteReceived_Client componentSystem, ProjectM.Gameplay.Clan.ClanSystem_InviteReceived_Client/<>c__DisplayClass2_0& displayClass)

		if (constant1 == 0)
		endif
        

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.LocalUser> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.LocalUser>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_LocalUser_0 = constant20
		this._ComponentDataFromEntity_LocalUser_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Network.User>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_User_1 = constant23
		this._ComponentDataFromEntity_User_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_InviteReceived_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Clan.ClanSystem_InviteReceived_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Clan.ClanSystem_InviteReceived_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Clan.ClanSystem_InviteReceived_Client/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


