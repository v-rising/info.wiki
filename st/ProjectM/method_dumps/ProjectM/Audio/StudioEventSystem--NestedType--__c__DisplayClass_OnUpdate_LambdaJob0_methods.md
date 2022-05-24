Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Audio.StudioEventInstance& eventInstance)

		if ( != 0)

		    System.Single value = .Value

		    FMOD.RESULT rESULT = eventInstance.setPitch(value) //(Single pitch)
		endif
        

		if ( == 0)
            goto INSN_1847D1104
        endif

		System.Single value2 = .Value

		FMOD.RESULT rESULT2 = eventInstance.setVolume(value2) //(Single volume)

		INSN_1847D1104:

		if ( == 0)
            goto INSN_1847D112C
        endif

		System.Single value3 = .Value
		System.Int32 3 = 3

		FMOD.RESULT rESULT3 = eventInstance.setProperty(3, value3) //(EVENT_PROPERTY index, Single value)

		INSN_1847D112C:

		if ( == 0)
            goto INSN_1847D1154
        endif

		System.Single value4 = .Value
		value3 = value4
		System.Int32 4 = 4

		FMOD.RESULT rESULT4 = eventInstance.setProperty(4, value3) //(EVENT_PROPERTY index, Single value)

		INSN_1847D1154:

		FMOD.RESULT playbackState = eventInstance.getPlaybackState()

		if ( != 2)
            goto INSN_1847D11D8
        endif

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)
            goto INSN_1847D11CA
        endif

		FMOD.RESULT rESULT5 = eventInstance.release()

		eventInstance.clearHandle()

		this.RemoveComponent<ProjectM.Audio.StudioEventInstance>(entity) //(Entity e)

		this.AddComponent<ProjectM.Audio.StudioEventInstance_Finished>(entity) //(Entity e)
		return

		INSN_1847D11CA:

		.DestroyEntity()

		INSN_1847D11D8:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Audio.StudioEventSystem/<>c__DisplayClass10_0& displayClass)
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Audio.StudioEventSystem/<>c__DisplayClass10_0& displayClass)
		displayClass.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Audio.StudioEventInstance studioEventInstance = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Audio.StudioEventSystem componentSystem, ProjectM.Audio.StudioEventSystem/<>c__DisplayClass10_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(StudioEventSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass10_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Audio.StudioEventDestroyOnCompletion> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Audio.StudioEventDestroyOnCompletion>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_StudioEventDestroyOnCompletion_0 = constant10
		this._ComponentDataFromEntity_StudioEventDestroyOnCompletion_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Audio.RunWithoutJobSystem_00002845$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Audio.StudioEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


