Type: <>c__DisplayClass_OnUpdate_LambdaJob4


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.ClanEvents_Client/ClanInviteResponse& acceptClanInvite, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local4 = 0
		ulong local7 = 0
		ProjectM.Network.InviteRequestResponse response = acceptClanInvite.Response

		if (response <= 2)

		    T item = .Item
		    System.Int32 1 = 1
		      = .

		    System.Boolean boolean = this.TryGetValue()

		    if (boolean != False)

		        System.Boolean boolean2 = .HasComponent(local4) //(Entity entity)

		        if (boolean2 != False)

		            System.Boolean isInClan = .IsInClan(local4) //(Team team)

		            if (isInClan == False)

		                if ( > local4)

		                    T item2 = .Item
		                      = .
		                      = .

		                    [instruction error - managed method being called is null]

		                    if (item2 != 0)

		                        [instruction error - managed method being called is null]

		                        if (item2 != 0)
                                    goto INSN_180AB9741
                                endif
		                    endif
                            
		                    local4 += 1
		                    local4 += 8
		                endif
                        
		                System.Int64 local23 = 2

		                INSN_180AB9741:

		                ..ctor(local4) //(T value)

		                T item3 = .Item
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .

		                T item4 = .Item
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .
		                EntityCommandBufferSafe commandBuffer = this.commandBuffer

		                Unity.Entities.Entity value = .Value
		                ulong local29 = 0

		                ProjectM.Shared.DestroyUtility.Destroy(commandBuffer, value, local29) //(EntityCommandBufferSafe commandBuffer, Entity entity, DestroyDebugReason debugReason)
		                  = value.

		                if (value != local23)
                            goto INSN_180AB9D5A
                        endif
		                EntityCommandBufferSafe commandBuffer2 = this.commandBuffer

		                .AddAllies(commandBuffer2, local29, local4) //(EntityCommandBufferSafe commandBuffer, Team teamA, Entity teamBEntity)

		                ..ctor()

		                .GetAlliedUsers(local4, local7) //(Entity team, NativeList`1 output)

		                .Add(local4) //(T& value)
		                EntityCommandBufferSafe commandBuffer3 = this.commandBuffer
		                ulong local36 = 0

		                ProjectM.Gameplay.Clan.ClanSystem_Server.SetClanRole()
		                ProjectM.PrefabGUID pvpProtectionBuffPrefabGUID = this.pvpProtectionBuffPrefabGUID
		                  = local4.
		                Unity.Entities.EntityManager entityManager = this.entityManager

		                System.Boolean boolean3 = ProjectM.BuffUtility.HasBuff(entityManager, local36, pvpProtectionBuffPrefabGUID) //(EntityManager entityManager, Entity entity, PrefabGUID buffPrefabGuid)
		                ulong local41 = 0
		                ulong local42 = 0

		                System.Int32 length = .Length

		                if (length <= 0)
                            goto INSN_180AB9CB7
                        endif

		                Unity.Entities.Entity item5 = .Item
		                ulong local45 = 0

		                [instruction error - managed method being called is null]

		                if (item5 == 0)
                            goto INSN_180AB9A48
                        endif
		                Unity.Entities.EntityManager entityManager2 = this.entityManager

		                System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.Controller>(entityManager2, item5, local45) //(EntityManager entityManager, Entity entity, T& component)

		                if (boolean4 == False)
                            goto INSN_180AB9A48
                        endif
		                Unity.Entities.EntityManager entityManager3 = this.entityManager
		                ProjectM.PrefabGUID pvpProtectionBuffPrefabGUID2 = this.pvpProtectionBuffPrefabGUID

		                if (boolean3 == False)
                            goto INSN_180AB9A11
                        endif
		                ulong local50 = 0

		                System.Boolean boolean5 = ProjectM.BuffUtility.HasBuff(entityManager3, item5, pvpProtectionBuffPrefabGUID2) //(EntityManager entityManager, Entity entity, PrefabGUID buffPrefabGuid)

		                if (boolean5 != False)
                            goto INSN_180AB9A48
                        endif

		                INSN_180AB9A11:

		                System.Boolean boolean6 = ProjectM.BuffUtility.TryGetBuff(entityManager3, item5, pvpProtectionBuffPrefabGUID2, local50) //(EntityManager entityManager, Entity entity, PrefabGUID buffPrefabGuid, Entity& buff)

		                if (boolean6 == False)
                            goto INSN_180AB9A48
                        endif
		                EntityCommandBufferSafe commandBuffer4 = this.commandBuffer
		                ulong local56 = 0

		                ProjectM.Shared.DestroyUtility.Destroy(commandBuffer4, item5, local56) //(EntityCommandBufferSafe commandBuffer, Entity entity, DestroyDebugReason debugReason)

		                INSN_180AB9A48:
		                EntityCommandBufferSafe commandBuffer5 = this.commandBuffer

		                T item6 = .Item
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .

		                Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.ClanEvents_Server/ClanModifiedEvent>()

		                Unity.Entities.DynamicBuffer`1<T> item7 = .Item
		                ulong local62 = 0

		                System.Int32 length2 = .Length

		                if (length2 <= 0)
                            goto INSN_180AB9C43
                        endif

		                while (local62 != local42)

		                    Unity.Entities.Entity item8 = .Item
		                    ulong local65 = 0
		                    ulong local66 = 0

		                    System.Int32 length3 = .Length

		                    if (length3 > 0)

		                        T item9 = .Item

		                        [instruction error - managed method being called is null]
		                        local66 += 1

		                        System.Int32 length4 = .Length

		                        if (local23 != 0)
                                    goto INSN_180AB9C1A
                                endif
		                    endif
                            

		                    [instruction error - managed method being called is null]
		                      = length3.

		                    System.Int32 int32 = .Add()

		                    INSN_180AB9C1A:
		                    local62 += 1

		                    System.Int32 length5 = .Length
		                endwhile
                        
		                goto INSN_180AB9C1A
                        

		                INSN_180AB9C43:
		                local42 += 1

		                System.Int32 length6 = .Length

		                if ( == 0)
                            goto INSN_180AB9CB7
                        endif
		                  = local65.
		                Unity.Entities.EntityManager entityManager4 = this.entityManager

		                System.Boolean boolean7 = ProjectM.BuffUtility.TryGetBuff()

		                if (boolean7 == False)
                            goto INSN_180AB9CB7
                        endif
		                EntityCommandBufferSafe commandBuffer6 = this.commandBuffer

		                ProjectM.Shared.DestroyUtility.Destroy()

		                INSN_180AB9CB7:
		                EntityCommandBufferSafe commandBuffer7 = this.commandBuffer

		                T item10 = .Item
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .

		                Unity.Entities.Entity entity2 = NetworkEvents.SendEvent<ProjectM.Network.ClanEvents_Server/ClanModifiedEvent>()

		                INSN_180AB9D5A:
		                EntityCommandBufferSafe commandBuffer8 = this.commandBuffer

		                Unity.Entities.Entity entity3 = NetworkEvents.SendEvent<ProjectM.Network.ClanEvents_Server/ClanInvitationResponse>()
		            else
		            else
		            endif
                    
		            EntityCommandBufferSafe commandBuffer9 = this.commandBuffer

		            T item11 = this.Item
		              = .
		              = .
		              = .
		              = .
		              = .
		              = .
		              = .

		            Unity.Entities.Entity entity4 = NetworkEvents.SendEvent<ProjectM.Network.ClanEvents_Server/AcceptClanInviteResultResponse>()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Clan.ClanSystem_Server/<>c__DisplayClass16_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = displayClass.networkIdToEntityMap
		this.networkIdToEntityMap = networkIdToEntityMap
		this.teamChecker = networkIdToEntityMap
		this.teamChecker = 
		this.teamChecker = networkIdToEntityMap
		this.teamChecker = 
		this.teamChecker = networkIdToEntityMap
		this.teamChecker = 
		this.teamChecker = networkIdToEntityMap
		this.teamChecker = 
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> existingClanInviteEntities = displayClass.existingClanInviteEntities
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.entityManager = entityManager
		ProjectM.PrefabGUID pvpProtectionBuffPrefabGUID = displayClass.pvpProtectionBuffPrefabGUID
		this.existingClanInviteEntities = existingClanInviteEntities
		this.pvpProtectionBuffPrefabGUID = pvpProtectionBuffPrefabGUID
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Clan.ClanSystem_Server/<>c__DisplayClass16_0& displayClass)
		displayClass.networkIdToEntityMap = constant1
		displayClass.teamChecker = constant1
		displayClass.teamChecker = 
		displayClass.teamChecker = constant1
		displayClass.teamChecker = 
		displayClass.teamChecker = constant1
		displayClass.teamChecker = 
		displayClass.teamChecker = constant1
		displayClass.teamChecker = 
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> existingClanInviteEntities = this.existingClanInviteEntities
		Unity.Entities.EntityManager entityManager = this.entityManager
		displayClass.entityManager = entityManager
		ProjectM.PrefabGUID pvpProtectionBuffPrefabGUID = this.pvpProtectionBuffPrefabGUID
		displayClass.existingClanInviteEntities = existingClanInviteEntities
		displayClass.pvpProtectionBuffPrefabGUID = pvpProtectionBuffPrefabGUID
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime3 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob4/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.ClanEvents_Client/ClanInviteResponse clanInviteResponse = .For(local5) //(Int32 i)

		    ProjectM.Network.FromCharacter fromCharacter = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Clan.ClanSystem_Server componentSystem, ProjectM.Gameplay.Clan.ClanSystem_Server/<>c__DisplayClass16_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ClanSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass16_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Team_0 = constant16
		this._ComponentDataFromEntity_Team_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ClanTeam> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.ClanTeam>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_ClanTeam_1 = constant20
		this._ComponentDataFromEntity_ClanTeam_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ClanInviteRequest> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.ClanInviteRequest>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_ClanInviteRequest_2 = constant24
		this._ComponentDataFromEntity_ClanInviteRequest_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Network.User>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_User_3 = constant27
		this._ComponentDataFromEntity_User_3.m_Cache = m_Cache4

		Unity.Entities.BufferFromEntity`1<ProjectM.AllyPermission> bufferFromEntity = .GetBufferFromEntity<ProjectM.AllyPermission>()
		  = bufferFromEntity.
		this._BufferFromEntity_AllyPermission_4 = constant29
		this. = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob4
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob4/ProjectM.Gameplay.Clan.RunWithoutJobSystem_000001AE$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob4
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob4 <>c__DisplayClass_OnUpdate_LambdaJob4 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob4>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Clan.ClanSystem_Server/ProjectM.Gameplay.Clan.<>c__DisplayClass_OnUpdate_LambdaJob4>()
		return


