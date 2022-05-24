Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerDestroyTagChildrenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.UnitCompositionActiveUnit>& activeUnits)
		ulong local3 = 0

		System.Int32 length = activeUnits.Length

		if (length > 0)

		    T item = .Item

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        T item2 = .Item

		        ProjectM.Shared.DestroyUtility.Destroy()
		    endif
            
		    local3 += 1

		    System.Int32 length2 = activeUnits.Length
		endif
        

		activeUnits.Clear()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerDestroyTagChildrenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UnitCompositionSpawnerDestroyTagChildrenSystem/<>c__DisplayClass0_0& displayClass)
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerDestroyTagChildrenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UnitCompositionSpawnerDestroyTagChildrenSystem/<>c__DisplayClass0_0& displayClass)
		displayClass.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerDestroyTagChildrenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UnitCompositionSpawnerDestroyTagChildrenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerDestroyTagChildrenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UnitCompositionSpawnerDestroyTagChildrenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		if (constant1 == 0)
		endif
        
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count <= 0)
            goto INSN_181C47E8E
        endif

		Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		local6 += 1

		INSN_181C47E8E:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerDestroyTagChildrenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UnitCompositionSpawnerDestroyTagChildrenSystem componentSystem, ProjectM.UnitCompositionSpawnerDestroyTagChildrenSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UnitCompositionSpawnerDestroyTagChildrenSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Health>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Health_0 = constant10
		this._ComponentDataFromEntity_Health_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerDestroyTagChildrenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UnitCompositionSpawnerDestroyTagChildrenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000AE2$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitCompositionSpawnerDestroyTagChildrenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UnitCompositionSpawnerDestroyTagChildrenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UnitCompositionSpawnerDestroyTagChildrenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UnitCompositionSpawnerDestroyTagChildrenSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


