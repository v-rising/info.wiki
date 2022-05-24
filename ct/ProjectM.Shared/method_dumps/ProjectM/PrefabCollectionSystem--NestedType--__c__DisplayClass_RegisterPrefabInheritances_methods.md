Type: <>c__DisplayClass_RegisterPrefabInheritances


	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabInheritances
	System.Void OriginalLambdaBody(ProjectM.RegisterPrefabInheritance& prefabInheritance)
		ulong local3 = 0

		System.Boolean boolean = this.TryGetFirstValue()

		if (boolean != False)

		    [instruction error - managed method being called is null]

		    if (boolean != False)
                goto INSN_181F49AA4
            endif

		    System.Boolean boolean2 = this.TryGetNextValue()

		    if (boolean2 == False)
		    endif
            

		    this.Add()

		    INSN_181F49AA4:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabInheritances
	System.Void ReadFromDisplayClass(ProjectM.PrefabCollectionSystem/<>c__DisplayClass121_0& displayClass)
		this.baseToVariantsMap = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabInheritances
	System.Void WriteToDisplayClass(ProjectM.PrefabCollectionSystem/<>c__DisplayClass121_0& displayClass)
		displayClass.baseToVariantsMap = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabInheritances
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabInheritances/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabInheritances
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabInheritances/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.RegisterPrefabInheritance registerPrefabInheritance = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabInheritances
	System.Void ScheduleTimeInitialize(ProjectM.PrefabCollectionSystem componentSystem, ProjectM.PrefabCollectionSystem/<>c__DisplayClass121_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(PrefabCollectionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass121_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabInheritances
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabInheritances/ProjectM.RunWithoutJobSystem_00000C1A$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabInheritances
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabInheritances <>c__DisplayClass_RegisterPrefabInheritances = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabInheritances>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabInheritances>()
		return


