Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.OnKillListener& listener)
		ulong local2 = 0
		ulong local3 = 0

		if (this.s_RunWithoutJobSystemDelegateFieldBurst > local2)
		    //UNKNOWN CLASS OFFSET READ HERE

		    [instruction error - managed method being called is null]

		    if (constant5 != 0)
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE

		        .Add()
		    endif
            
		    local3 += 1
		    local3 += 24
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.DeathEventListenerSystem/<>c__DisplayClass11_1& displayClass)
		ProjectM.DeathEventListenerSystem/<>c__DisplayClass11_0 cS$<>8__locals1 = displayClass.CS$<>8__locals1
		this.deathEvents = 0
		this.onKillCalls = constant2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.DeathEventListenerSystem/<>c__DisplayClass11_1& displayClass)
		displayClass.CS$<>8__locals1.deathEvents = constant1
		Unity.Collections.NativeList`1<ProjectM.DeathEventListenerSystem/OnKillCallResult> onKillCalls = this.onKillCalls
		displayClass.onKillCalls = onKillCalls
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.OnKillListener onKillListener = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.DeathEventListenerSystem componentSystem, ProjectM.DeathEventListenerSystem/<>c__DisplayClass11_1& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DeathEventListenerSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass11_1& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.RunWithoutJobSystem_000008F0$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


