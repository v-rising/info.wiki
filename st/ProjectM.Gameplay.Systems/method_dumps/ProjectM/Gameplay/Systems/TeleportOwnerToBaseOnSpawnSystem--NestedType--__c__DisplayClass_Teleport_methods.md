Type: <>c__DisplayClass_Teleport


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_Teleport
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.EntityOwner& spellOwner)

		T item = .Item
		ulong local4 = 0
		  = .

		if (this.s_RunWithoutJobSystemDelegateFieldBurst > local4)

		    T item2 = .Item
		      = .

		    System.Boolean isAllies = .IsAllies()

		    if (isAllies == False)
		        local4 += 1
		        local4 += 8
		    else

		        T item3 = .Item
		          = .

		        .set_Item()

		        .set_Item()
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_Teleport
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem/<>c__DisplayClass3_0& displayClass)
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> respawnPoints = displayClass.respawnPoints
		this.respawnPoints = respawnPoints
		this.teamChecker = respawnPoints
		this.teamChecker = 
		this.teamChecker = respawnPoints
		this.teamChecker = 
		this.teamChecker = respawnPoints
		this.teamChecker = 
		this.teamChecker = respawnPoints
		this.teamChecker = 
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation = displayClass.getTranslation
		Unity.Entities.LookupCache m_Cache = displayClass.getTranslation.m_Cache
		this.getTranslation = getTranslation
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LastTranslation> getLastTranslation = displayClass.getLastTranslation
		this.getTranslation.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.getLastTranslation.m_Cache
		this.getLastTranslation = getLastTranslation
		this.getLastTranslation.m_Cache = m_Cache2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_Teleport
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem/<>c__DisplayClass3_0& displayClass)
		displayClass.respawnPoints = constant1
		displayClass.teamChecker = constant1
		displayClass.teamChecker = 
		displayClass.teamChecker = constant1
		displayClass.teamChecker = 
		displayClass.teamChecker = constant1
		displayClass.teamChecker = 
		displayClass.teamChecker = constant1
		displayClass.teamChecker = 
		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> getTranslation = this.getTranslation
		Unity.Entities.LookupCache m_Cache = this.getTranslation.m_Cache
		displayClass.getTranslation = getTranslation
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LastTranslation> getLastTranslation = this.getLastTranslation
		displayClass.getTranslation.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.getLastTranslation.m_Cache
		displayClass.getLastTranslation = getLastTranslation
		displayClass.getLastTranslation.m_Cache = m_Cache2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_Teleport
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_Teleport/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_Teleport
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_Teleport/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_Teleport
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem componentSystem, ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(TeleportOwnerToBaseOnSpawnSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Team_0 = constant10
		this._ComponentDataFromEntity_Team_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_Teleport
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_Teleport/ProjectM.Gameplay.Systems.RunWithoutJobSystem_0000166B$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_Teleport
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_Teleport <>c__DisplayClass_Teleport = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_Teleport>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_Teleport>()
		return


