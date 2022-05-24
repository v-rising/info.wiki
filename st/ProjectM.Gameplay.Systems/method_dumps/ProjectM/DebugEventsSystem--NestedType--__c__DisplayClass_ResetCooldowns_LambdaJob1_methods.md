Type: <>c__DisplayClass_ResetCooldowns_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.AbilityChargesState& chargesState, ProjectM.AbilityChargesData& chargesData)
		chargesState.ChargeTime = 0
		System.Int32 maxCharges = chargesData.MaxCharges
		chargesState.CurrentCharges = maxCharges
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.AbilityChargesState abilityChargesState = runtimes.For(local5) //(Int32 i)

		    ProjectM.AbilityChargesData abilityChargesData = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(abilityChargesState, abilityChargesData) //(AbilityChargesState& chargesState, AbilityChargesData& chargesData)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.DebugEventsSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(DebugEventsSystem componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob1/ProjectM.RunWithoutJobSystem_000006CE$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob1 <>c__DisplayClass_ResetCooldowns_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ResetCooldowns_LambdaJob1>()
		return


