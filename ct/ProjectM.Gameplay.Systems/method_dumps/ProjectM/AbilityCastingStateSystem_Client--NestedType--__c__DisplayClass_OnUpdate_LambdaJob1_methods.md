Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.AbilityCastStartedEvent& castStartedEvent)

		if (constant1 == 0)
		endif
        
		ulong local3 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ( != 0)
            goto INSN_181BDF528
        endif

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

		System.Boolean isEmpty = .IsEmpty

		if (isEmpty != False)
            goto INSN_181BDF528
        endif

		System.Boolean boolean = .HasComponent()

		if (boolean == False)
            goto INSN_181BDF528
        endif

		ProjectM.Shared.DestroyUtility.Destroy()
		ulong local12 = 0

		[instruction error - managed method being called is null]

		System.TimeSpan timeSpan = System.TimeSpan.FromTicks(boolean) //(Int64 value)

		INSN_181BDF528:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.AbilityCastingStateSystem_Client/<>c__DisplayClass2_0& displayClass)
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.AbilityCastingStateSystem_Client/<>c__DisplayClass2_0& displayClass)
		displayClass.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.AbilityCastStartedEvent abilityCastStartedEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.AbilityCastingStateSystem_Client componentSystem, ProjectM.AbilityCastingStateSystem_Client/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityCastingStateSystem_Client componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityBar_Client> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AbilityBar_Client>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_AbilityBar_Client_0 = constant13
		this._ComponentDataFromEntity_AbilityBar_Client_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Stunlock.Sequencer.AbilitySequence> componentDataFromEntity2 = .GetComponentDataFromEntity<Stunlock.Sequencer.AbilitySequence>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_AbilitySequence_1 = constant15
		this._ComponentDataFromEntity_AbilitySequence_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.RunWithoutJobSystem_000000A0$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


