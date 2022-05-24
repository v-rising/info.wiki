Type: <>c__DisplayClass_OnUpdate_LambdaJob3


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.ClanEvents_Client/InvitePlayerToClan& invitePlayerToClan, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local7 = 0

		System.Boolean isValid = ProjectM.Shared.FixedStringExtensions.IsValid()

		if (isValid != False)

		    T item = invitePlayerToClan.Item
		    ulong local17 = 0
		    ulong local19 = 0
		      = .

		    System.Boolean boolean = this.TryGetClanEntity()

		    if (boolean != False)

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		        ulong local23 = 0

		        System.Int32 length = .Length

		        if (length > 0)

		            T item3 = .Item
		              = .

		            System.Boolean boolean2 = .HasComponent()

		            if (boolean2 != False)
		                local19 += 1
		            endif
                    
		            local23 += 1

		            System.Int32 length2 = .Length
		        endif
                

		        System.Boolean boolean3 = .ContainsKey(local5) //(TKey key)

		        if (boolean3 == False)
                    goto INSN_1821E5354
                endif

		        System.Int32 item4 = .Item

		        INSN_1821E5354:
		        ulong local30 = 0

		        if ( <= local30)
                    goto INSN_1821E5493
                endif
		        ulong local31 = 0

		        T item5 = .Item
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        System.String string = .ToString()

		        System.String string2 = string.ToLower()
		          = invitePlayerToClan.
		          = invitePlayerToClan.
		          = invitePlayerToClan.

		        System.String string3 = string.ToString()

		        System.String string4 = string3.ToLower()

		        [instruction error - managed method being called is null]

		        if (string4 != 0)
                    goto INSN_1821E56A8
                endif
		        local30 += 1
		        local31 += 8

		        INSN_1821E5493:
		        System.Int32 maxClanSize = this.maxClanSize

		        if (local19 >= maxClanSize)
                    goto INSN_1821E592F
                endif

		        if (string4 >= maxClanSize)
                    goto INSN_1821E5927
                endif

		        Unity.Entities.Entity value = .Value

		        [instruction error - managed method being called is null]

		        if (value != 0)
                    goto INSN_1821E5917
                endif

		        Unity.Entities.Entity value2 = .Value

		        System.Boolean boolean4 = .HasComponent(value2) //(Entity entity)

		        if (boolean4 == False)
                    goto INSN_1821E590F
                endif

		        T value3 = .Value
		          = .

		        System.Boolean isInClan = this.IsInClan()

		        if (isInClan != False)
                    goto INSN_1821E5907
                endif
		        ulong local53 = 0

		        if ( <= local53)
                    goto INSN_1821E55FD
                endif
		        ulong local54 = 0

		        T item6 = this.Item
		          = .
		          = .

		        Unity.Entities.Entity value4 = .Value

		        [instruction error - managed method being called is null]

		        if (value4 != 0)
                    goto INSN_1821E57ED
                endif
		        local53 += 1
		        local54 += 8

		        INSN_1821E55FD:
		        Unity.Entities.Entity clanPrefab = this.clanPrefab
		        ulong local61 = 0

		        Unity.Entities.Entity entity = .Instantiate(clanPrefab) //(Entity e)
		        EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer

		        this.AddAllies(spawnCommandBuffer, local61, entity) //(EntityCommandBufferSafe commandBuffer, Team teamA, Entity teamBEntity)

		        System.Boolean boolean5 = .ContainsKey(entity) //(TKey key)

		        if (boolean5 == False)
                    goto INSN_1821E57F8
                endif

		        System.Int32 item7 = .Item
		        System.Int32 local67 = item7 + 1

		        INSN_1821E56A8:

		        T item8 = .Item
		          = .

		        System.Boolean boolean6 = .HasComponent()

		        if (boolean6 == False)
                    goto INSN_1821E5488
                endif

		        ..ctor()
		        Unity.Collections.NativeArray`1<Unity.Entities.Entity> userEntities = this.userEntities

		        ..ctor(userEntities) //(T value)

		        T item9 = .Item
		          = .

		        ..ctor()

		        INSN_1821E57ED:

		        INSN_1821E57F8:

		        .set_Item()
		        Unity.Entities.Entity clanInvitePrefab = this.clanInvitePrefab

		        Unity.Entities.Entity entity2 = .Instantiate(clanInvitePrefab) //(Entity e)

		        [instruction error - managed method being called is null]
		          = entity2.

		        Unity.Entities.Entity value5 = .Value

		        [instruction error - managed method being called is null]
		          = value5.

		        [instruction error - managed method being called is null]
		          = value5.

		        .AssertEntitySpawnedWithinECB(entity2) //(Entity entity)

		        [instruction error - managed method being called is null]

		        INSN_1821E5907:

		        INSN_1821E590F:

		        INSN_1821E5917:

		        INSN_1821E5927:

		        INSN_1821E592F:
		        EntityCommandBufferSafe commandBuffer = this.commandBuffer
		          = invitePlayerToClan.
		          = invitePlayerToClan.
		          = invitePlayerToClan.

		        T item10 = .Item
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        Unity.Entities.Entity entity3 = NetworkEvents.SendEvent<ProjectM.Network.ClanEvents_Server/ClanInvitationResult>()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Clan.ClanSystem_Server/<>c__DisplayClass16_0& displayClass)
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		this. = 
		Unity.Entities.BufferFromEntity`1<ProjectM.TeamAllies> getTeamAllies = displayClass.getTeamAllies
		System.Int32 maxClanSize = displayClass.maxClanSize
		  = displayClass.
		this.maxClanSize = maxClanSize
		Unity.Entities.Entity clanPrefab = displayClass.clanPrefab
		this.getTeamAllies = getTeamAllies
		this.clanPrefab = clanPrefab
		Unity.Entities.Entity clanInvitePrefab = displayClass.clanInvitePrefab
		this. = 
		this.clanInvitePrefab = clanInvitePrefab
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Int32> requestsPerClan = displayClass.requestsPerClan
		this.requestsPerClan = requestsPerClan
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> userEntities = displayClass.userEntities
		this.userEntities = userEntities
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> existingClanInviteEntities = displayClass.existingClanInviteEntities
		this.existingClanInviteEntities = existingClanInviteEntities
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob3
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
		Unity.Entities.BufferFromEntity`1<ProjectM.TeamAllies> getTeamAllies = this.getTeamAllies
		System.Int32 maxClanSize = this.maxClanSize
		  = this.
		displayClass.maxClanSize = maxClanSize
		Unity.Entities.Entity clanPrefab = this.clanPrefab
		displayClass.getTeamAllies = getTeamAllies
		displayClass.clanPrefab = clanPrefab
		Unity.Entities.Entity clanInvitePrefab = this.clanInvitePrefab
		displayClass. = 
		displayClass.clanInvitePrefab = clanInvitePrefab
		Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Int32> requestsPerClan = this.requestsPerClan
		displayClass.requestsPerClan = requestsPerClan
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> userEntities = this.userEntities
		displayClass.userEntities = userEntities
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> existingClanInviteEntities = this.existingClanInviteEntities
		displayClass.existingClanInviteEntities = existingClanInviteEntities
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime3 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob3/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.ClanEvents_Client/InvitePlayerToClan invitePlayerToClan = .For(local5) //(Int32 i)

		    ProjectM.Network.FromCharacter fromCharacter = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Clan.ClanSystem_Server componentSystem, ProjectM.Gameplay.Clan.ClanSystem_Server/<>c__DisplayClass16_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ClanSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass16_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Team_0 = constant17
		this._ComponentDataFromEntity_Team_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.UserTeam> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.UserTeam>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_UserTeam_1 = constant21
		this._ComponentDataFromEntity_UserTeam_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Network.User>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_User_2 = constant25
		this._ComponentDataFromEntity_User_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Controller> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Controller>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Controller_3 = constant29
		this._ComponentDataFromEntity_Controller_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.IsConnected> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.Network.IsConnected>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_IsConnected_4 = constant33
		this._ComponentDataFromEntity_IsConnected_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ClanInviteRequest> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.ClanInviteRequest>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_ClanInviteRequest_5 = constant35
		this._ComponentDataFromEntity_ClanInviteRequest_5.m_Cache = m_Cache6
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob3
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob3 <>c__DisplayClass_OnUpdate_LambdaJob3 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob3>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob3>()
		return


