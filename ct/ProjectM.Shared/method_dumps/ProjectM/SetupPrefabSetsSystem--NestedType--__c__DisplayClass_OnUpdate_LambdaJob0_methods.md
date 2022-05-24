Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.SetupPrefabSetsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<ProjectM.PrefabSetSourceObjectBuffer> sourceBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.PrefabSetBuffer> prefabSetBuffer)
		ulong local3 = 0
		ulong local4 = 0

		prefabSetBuffer.Clear()

		System.Int32 length = sourceBuffer.Length

		if (length > 0)

		    ProjectM.PrefabSetSourceObjectBuffer item = sourceBuffer.Item
		    ProjectM.PrefabGUID local8 = item.PrefabGUID
		    ProjectM.PrefabGUID local9 = item.PrefabGUID

		    ProjectM.SetupPrefabSetsSystem.TryAdd()
		    System.Int32 local12 = local9.GuidHash

		    System.Boolean boolean = this.TryGetFirstValue(local12, local4, local3) //(TKey key, TValue& item, NativeMultiHashMapIterator`1& it)

		    if (boolean != False)

		        ProjectM.SetupPrefabSetsSystem.TryAdd()

		        System.Boolean boolean2 = this.TryGetNextValue(local4, local3) //(TValue& item, NativeMultiHashMapIterator`1& it)

		        if (boolean2 == False)
		        endif
                
		        local4 += 1

		        System.Int32 length2 = sourceBuffer.Length
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupPrefabSetsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.SetupPrefabSetsSystem/<>c__DisplayClass1_0& displayClass)
		this.baseToVariantsLookupMap = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupPrefabSetsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.SetupPrefabSetsSystem/<>c__DisplayClass1_0& displayClass)
		displayClass.baseToVariantsLookupMap = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupPrefabSetsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.SetupPrefabSetsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupPrefabSetsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.SetupPrefabSetsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupPrefabSetsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.SetupPrefabSetsSystem componentSystem, ProjectM.SetupPrefabSetsSystem/<>c__DisplayClass1_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SetupPrefabSetsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass1_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupPrefabSetsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SetupPrefabSetsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_000009C0$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupPrefabSetsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SetupPrefabSetsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SetupPrefabSetsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.SetupPrefabSetsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


