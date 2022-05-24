Type: <>c__DisplayClass_Pull_TeamJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_TeamSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_TeamJob
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement> blackboardData, ProjectM.Sequencer.Pull_Team& pullInput)
		ulong local3 = 0

		..ctor()

		Unity.Entities.Entity entity = local4.ReadRegister<Unity.Entities.Entity>()

		System.Boolean boolean = this.HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		    System.Int32 local14 = syncedEntityOrNull.Index
		    System.Int32 toTeamRegister = pullInput.ToTeamRegister

		    local4.WriteRegister<System.Int32>(toTeamRegister, 1) //(Int32 registerIndex, T value)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_TeamSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_TeamJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Sequencer.Pull_TeamSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_TeamJob/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_TeamSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_TeamJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Sequencer.Pull_TeamSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_TeamJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.Sequencer.Pull_Team pull_Team = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_TeamSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_TeamJob
	System.Void ScheduleTimeInitialize(ProjectM.Sequencer.Pull_TeamSystem componentSystem)

		.ScheduleTimeInitialize(componentSystem) //(Pull_TeamSystem componentSystem)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Team> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Team>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Team_0 = constant10
		this. = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_TeamSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_TeamJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.Pull_TeamSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_TeamJob/ProjectM.Sequencer.RunWithoutJobSystem_00001DFD$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_TeamSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_TeamJob
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.Pull_TeamSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_TeamJob <>c__DisplayClass_Pull_TeamJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Sequencer.Pull_TeamSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_TeamJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Sequencer.Pull_TeamSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_TeamJob>()
		return


