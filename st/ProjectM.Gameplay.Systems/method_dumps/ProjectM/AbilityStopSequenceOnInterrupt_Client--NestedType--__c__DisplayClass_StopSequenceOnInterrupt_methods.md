Type: <>c__DisplayClass_StopSequenceOnInterrupt


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStopSequenceOnInterrupt_Client/ProjectM.<>c__DisplayClass_StopSequenceOnInterrupt
	System.Void OriginalLambdaBody(ProjectM.AbilityInterruptedEvent& interruptedEvent)

		System.Boolean boolean = .HasComponent()

		if (boolean != False)

		    T item = .Item
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        this.Add()
		        ulong local5 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStopSequenceOnInterrupt_Client/ProjectM.<>c__DisplayClass_StopSequenceOnInterrupt
	System.Void ReadFromDisplayClass(ProjectM.AbilityStopSequenceOnInterrupt_Client/<>c__DisplayClass3_0& displayClass)
		Unity.Collections.NativeList`1<ProjectM.SequenceState> sequencesToDestroy = displayClass.sequencesToDestroy
		this.sequencesToDestroy = sequencesToDestroy
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStopSequenceOnInterrupt_Client/ProjectM.<>c__DisplayClass_StopSequenceOnInterrupt
	System.Void WriteToDisplayClass(ProjectM.AbilityStopSequenceOnInterrupt_Client/<>c__DisplayClass3_0& displayClass)
		displayClass.sequencesToDestroy = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStopSequenceOnInterrupt_Client/ProjectM.<>c__DisplayClass_StopSequenceOnInterrupt
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.AbilityStopSequenceOnInterrupt_Client/ProjectM.<>c__DisplayClass_StopSequenceOnInterrupt/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStopSequenceOnInterrupt_Client/ProjectM.<>c__DisplayClass_StopSequenceOnInterrupt
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityStopSequenceOnInterrupt_Client/ProjectM.<>c__DisplayClass_StopSequenceOnInterrupt/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.AbilityInterruptedEvent abilityInterruptedEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStopSequenceOnInterrupt_Client/ProjectM.<>c__DisplayClass_StopSequenceOnInterrupt
	System.Void ScheduleTimeInitialize(ProjectM.AbilityStopSequenceOnInterrupt_Client componentSystem, ProjectM.AbilityStopSequenceOnInterrupt_Client/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityStopSequenceOnInterrupt_Client componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityBar_Client> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AbilityBar_Client>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_AbilityBar_Client_0 = constant12
		this._ComponentDataFromEntity_AbilityBar_Client_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Stunlock.Sequencer.SequenceInstance> componentDataFromEntity2 = .GetComponentDataFromEntity<Stunlock.Sequencer.SequenceInstance>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_SequenceInstance_1 = constant14
		this._ComponentDataFromEntity_SequenceInstance_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStopSequenceOnInterrupt_Client/ProjectM.<>c__DisplayClass_StopSequenceOnInterrupt
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityStopSequenceOnInterrupt_Client/ProjectM.<>c__DisplayClass_StopSequenceOnInterrupt/ProjectM.RunWithoutJobSystem_000001A1$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityStopSequenceOnInterrupt_Client/ProjectM.<>c__DisplayClass_StopSequenceOnInterrupt
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityStopSequenceOnInterrupt_Client/ProjectM.<>c__DisplayClass_StopSequenceOnInterrupt <>c__DisplayClass_StopSequenceOnInterrupt = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityStopSequenceOnInterrupt_Client/ProjectM.<>c__DisplayClass_StopSequenceOnInterrupt>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityStopSequenceOnInterrupt_Client/ProjectM.<>c__DisplayClass_StopSequenceOnInterrupt>()
		return


