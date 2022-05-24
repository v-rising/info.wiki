Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.CharacterVoiceActivity& userVoice)
		userVoice.TimeSinceUpdate = constant5

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.ControlledBy item = .Item
		else
		    ulong local5 = 0
		endif
        
		userVoice.VOIPUsername = local5
		userVoice.TimeSinceUpdate = 0
		userVoice.IsSpeaking = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.VivoxConnectionSystem/<>c__DisplayClass18_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ControlledBy> getControlledBy = displayClass.getControlledBy
		Unity.Entities.LookupCache m_Cache = displayClass.getControlledBy.m_Cache
		this.deltaTime = constant1
		this.getControlledBy = getControlledBy
		this.getControlledBy.m_Cache = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.VivoxConnectionSystem/<>c__DisplayClass18_0& displayClass)
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ControlledBy> getControlledBy = this.getControlledBy
		Unity.Entities.LookupCache m_Cache = this.getControlledBy.m_Cache
		displayClass.deltaTime = constant1
		displayClass.getControlledBy = getControlledBy
		displayClass.getControlledBy.m_Cache = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.CharacterVoiceActivity characterVoiceActivity = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.VivoxConnectionSystem componentSystem, ProjectM.VivoxConnectionSystem/<>c__DisplayClass18_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(VivoxConnectionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass18_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00001AE5$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


