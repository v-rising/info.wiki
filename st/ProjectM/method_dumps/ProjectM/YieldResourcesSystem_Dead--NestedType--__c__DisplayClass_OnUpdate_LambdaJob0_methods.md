Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.YieldResourcesSystem_Dead/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation, Unity.Entities.DynamicBuffer`1<ProjectM.YieldResourcesOnDamageTaken>& yieldResources)
		ulong local4 = 0
		ulong local5 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item

		    T item2 = .Item

		    if (constant20 > 0)
		        ulong local12 = 0

		        Unity.Entities.Entity entity = this.CreateEntity()
		        ulong local14 = 0

		        this..ctor(local12) //(T value)

		        this..ctor(local12) //(T value)

		        T item3 = this.Item
		          = translation.
		    endif
            
		    local5 += 1

		    System.Int32 length2 = .Length
		endif
        

		this.AddComponent<ProjectM.Handled>(entity) //(Entity e)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.YieldResourcesSystem_Dead/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.YieldResourcesSystem_Dead/<>c__DisplayClass3_0& displayClass)
		this.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.YieldResourcesSystem_Dead/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.YieldResourcesSystem_Dead/<>c__DisplayClass3_0& displayClass)
		displayClass.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.YieldResourcesSystem_Dead/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.YieldResourcesSystem_Dead/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.YieldResourcesOnDamageTaken> runtime_yieldResources = runtimes.runtime_yieldResources
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.YieldResourcesSystem_Dead/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.YieldResourcesSystem_Dead/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.YieldResourcesSystem_Dead/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.YieldResourcesSystem_Dead componentSystem, ProjectM.YieldResourcesSystem_Dead/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(YieldResourcesSystem_Dead componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.YieldResourcesSystem_Dead/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.YieldResourcesSystem_Dead/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000A44$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.YieldResourcesSystem_Dead/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.YieldResourcesSystem_Dead/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.YieldResourcesSystem_Dead/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.YieldResourcesSystem_Dead/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


