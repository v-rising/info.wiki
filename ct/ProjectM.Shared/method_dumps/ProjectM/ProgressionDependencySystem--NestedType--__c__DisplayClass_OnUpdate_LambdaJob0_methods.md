Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionDependencySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.RegisterPrefab& registerPrefab)
		ulong local2 = 0

		ProjectM.PrefabGUID item = .Item
		System.Int32 local4 = item.GuidHash

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		    ulong local7 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        ProjectM.ProgressionDependencyElement item3 = .Item
		        ProjectM.PrefabGUID local11 = item3.PrefabGuid
		        ProjectM.PrefabGUID local12 = item3.PrefabGuid

		        .Add(local4, local11) //(TKey key, TValue item)
		        System.Int32 local13 = local12.GuidHash

		        .set_Item(local13, local4) //(TKey key, TValue value)
		        local7 += 1

		        System.Int32 length2 = .Length
		    endif
            
		endif
        

		System.Boolean boolean2 = .HasComponent()

		if (boolean2 == False)
            goto INSN_181F46444
        endif

		ProjectM.ProgressionUserContentDependency item4 = .Item
		ProjectM.Shared.UserContentFlags local17 = item4.Value

		.set_Item(local4, local17) //(TKey key, TValue value)

		INSN_181F46444:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionDependencySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ProgressionDependencySystem/<>c__DisplayClass11_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.ProgressionDependencyElement> getProgressionDependencyBuffer = displayClass.getProgressionDependencyBuffer
		  = displayClass.
		this.getProgressionDependencyBuffer = getProgressionDependencyBuffer
		this. = 
		Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> forwardDependencies = displayClass.forwardDependencies
		this.forwardDependencies = forwardDependencies
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> dependencies = displayClass.dependencies
		this.dependencies = dependencies
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.Shared.UserContentFlags> userContentDependencies = displayClass.userContentDependencies
		this.userContentDependencies = userContentDependencies
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionDependencySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ProgressionDependencySystem/<>c__DisplayClass11_0& displayClass)
		  = this.
		displayClass.getProgressionDependencyBuffer = constant1
		displayClass. = 
		Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> forwardDependencies = this.forwardDependencies
		displayClass.forwardDependencies = forwardDependencies
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> dependencies = this.dependencies
		displayClass.dependencies = dependencies
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.Shared.UserContentFlags> userContentDependencies = this.userContentDependencies
		displayClass.userContentDependencies = userContentDependencies
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionDependencySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.ProgressionDependencySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionDependencySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ProgressionDependencySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.RegisterPrefab registerPrefab = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionDependencySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ProgressionDependencySystem componentSystem, ProjectM.ProgressionDependencySystem/<>c__DisplayClass11_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ProgressionDependencySystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass11_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_0 = constant13
		this._ComponentDataFromEntity_PrefabGUID_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ProgressionUserContentDependency> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.ProgressionUserContentDependency>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_ProgressionUserContentDependency_1 = constant15
		this._ComponentDataFromEntity_ProgressionUserContentDependency_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionDependencySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ProgressionDependencySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000C3A$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionDependencySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.ProgressionDependencySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ProgressionDependencySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ProgressionDependencySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


