Type: <>c__DisplayClass_FindClanInvites


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanInvites
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ClanInviteRequest& clanInviteRequest, ProjectM.Age& age)
		ulong local4 = 0
		ulong local5 = 0

		System.Boolean boolean = .TryGetSyncedEntity(entity) //(Entity& entity)

		if (boolean != False)

		    System.Boolean boolean2 = .TryGetSyncedEntity(local5) //(Entity& entity)

		    if (boolean2 != False)
		        ulong local10 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (boolean2 != False)

		            [instruction error - managed method being called is null]

		            if (boolean2 != False)

		                System.Boolean boolean3 = .HasComponent(local5) //(Entity entity)

		                if (boolean3 == False)
                            goto INSN_181A015C2
                        endif

		                T item = .Item
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .

		                Unity.Entities.Entity syncedEntityOrNull = clanInviteRequest.GetSyncedEntityOrNull()
		                ulong local17 = 0
		                  = syncedEntityOrNull.
		                  = syncedEntityOrNull.
		                  = syncedEntityOrNull.
		                  = syncedEntityOrNull.
		                  = syncedEntityOrNull.
		                  = syncedEntityOrNull.
		                  = syncedEntityOrNull.
		                  = syncedEntityOrNull.
		                  = syncedEntityOrNull.

		                clanInviteRequest..ctor(local17) //(T value)
		                this.invitedData = constant24
		                this. = 
		                this. = constant24
		                this. = 
		                this. = constant24
		                this. = 
		                this. = constant24
		                this. = 
		                this. = constant24
		            else

		                System.Boolean boolean4 = .HasComponent()

		                if (boolean4 != False)

		                    System.Boolean boolean5 = clanInviteRequest.TryGetSyncedEntity(local5) //(Entity& entity)

		                    if (boolean5 != False)

		                        [instruction error - managed method being called is null]

		                        if (boolean5 == False)

		                            T item2 = local5.Item
		                              = .
		                              = .
		                              = .
		                              = .

		                            ..ctor()

		                            .Add()
		                        endif
                                
		                        return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanInvites
	System.Void ReadFromDisplayClass(ProjectM.UI.ClanClientSystem/<>c__DisplayClass12_0& displayClass)
		System.Nullable`1<ProjectM.UI.ClanInvitedEntry/Data> invitedData = displayClass.invitedData
		Unity.Entities.Entity localUserEntity = displayClass.localUserEntity
		  = displayClass.
		this.localUserEntity = localUserEntity
		Unity.Entities.Entity clanEntity = displayClass.clanEntity
		this.invitedData = invitedData
		this.clanEntity = clanEntity
		  = displayClass.
		this. = 
		  = displayClass.
		this. = invitedData
		  = displayClass.
		this. = 
		  = displayClass.
		this. = invitedData
		  = displayClass.
		this. = 
		  = displayClass.
		this. = invitedData
		  = displayClass.
		this. = 
		this. = invitedData
		Unity.Collections.NativeList`1<ProjectM.UI.ClanInvitePlayerEntry/Data> clanPlayerInvites = displayClass.clanPlayerInvites
		this.clanPlayerInvites = clanPlayerInvites
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanInvites
	System.Void WriteToDisplayClass(ProjectM.UI.ClanClientSystem/<>c__DisplayClass12_0& displayClass)
		System.Nullable`1<ProjectM.UI.ClanInvitedEntry/Data> invitedData = this.invitedData
		  = this.
		displayClass.localUserEntity = constant1
		Unity.Entities.Entity clanEntity = this.clanEntity
		displayClass.invitedData = invitedData
		displayClass.clanEntity = clanEntity
		  = this.
		displayClass. = 
		  = this.
		displayClass. = invitedData
		  = this.
		displayClass. = 
		  = this.
		displayClass. = invitedData
		  = this.
		displayClass. = 
		  = this.
		displayClass. = invitedData
		  = this.
		displayClass. = 
		displayClass. = invitedData
		Unity.Collections.NativeList`1<ProjectM.UI.ClanInvitePlayerEntry/Data> clanPlayerInvites = this.clanPlayerInvites
		displayClass.clanPlayerInvites = clanPlayerInvites
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanInvites
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanInvites/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanInvites
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanInvites/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.ClanInviteRequest clanInviteRequest = .For(local5) //(Int32 i)

		    ProjectM.Age age = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanInvites
	System.Void ScheduleTimeInitialize(ProjectM.UI.ClanClientSystem componentSystem, ProjectM.UI.ClanClientSystem/<>c__DisplayClass12_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ClanClientSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass12_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.UserClient> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Network.UserClient>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_UserClient_0 = constant13
		this._ComponentDataFromEntity_UserClient_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ClanTeam> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.ClanTeam>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_ClanTeam_1 = constant15
		this._ComponentDataFromEntity_ClanTeam_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanInvites
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanInvites/ProjectM.UI.RunWithoutJobSystem_00000494$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanInvites
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanInvites <>c__DisplayClass_FindClanInvites = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanInvites>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.ClanClientSystem/ProjectM.UI.<>c__DisplayClass_FindClanInvites>()
		return


