Type: <>c__DisplayClass_CleanUpWeakRefs


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CleanUpWeakRefsSystem/ProjectM.Network.<>c__DisplayClass_CleanUpWeakRefs
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.NetworkId& networkId, ProjectM.Network.NetworkSnapshot& networkSnapshotType)

		this.DestroyEntity()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CleanUpWeakRefsSystem/ProjectM.Network.<>c__DisplayClass_CleanUpWeakRefs
	System.Void ReadFromDisplayClass(ProjectM.Network.CleanUpWeakRefsSystem/<>c__DisplayClass2_0& displayClass)
		  = displayClass.
		this.weakRefTracker = constant1
		  = displayClass.
		this. = 
		this. = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CleanUpWeakRefsSystem/ProjectM.Network.<>c__DisplayClass_CleanUpWeakRefs
	System.Void WriteToDisplayClass(ProjectM.Network.CleanUpWeakRefsSystem/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.weakRefTracker = constant1
		  = this.
		displayClass. = 
		displayClass. = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CleanUpWeakRefsSystem/ProjectM.Network.<>c__DisplayClass_CleanUpWeakRefs
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Network.CleanUpWeakRefsSystem/ProjectM.Network.<>c__DisplayClass_CleanUpWeakRefs/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CleanUpWeakRefsSystem/ProjectM.Network.<>c__DisplayClass_CleanUpWeakRefs
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.CleanUpWeakRefsSystem/ProjectM.Network.<>c__DisplayClass_CleanUpWeakRefs/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.NetworkId networkId = .For(local5) //(Int32 i)

		    ProjectM.Network.NetworkSnapshot networkSnapshot = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CleanUpWeakRefsSystem/ProjectM.Network.<>c__DisplayClass_CleanUpWeakRefs
	System.Void ScheduleTimeInitialize(ProjectM.Network.CleanUpWeakRefsSystem componentSystem, ProjectM.Network.CleanUpWeakRefsSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CleanUpWeakRefsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CleanUpWeakRefsSystem/ProjectM.Network.<>c__DisplayClass_CleanUpWeakRefs
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.CleanUpWeakRefsSystem/ProjectM.Network.<>c__DisplayClass_CleanUpWeakRefs/ProjectM.Network.RunWithoutJobSystem_0000017D$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.CleanUpWeakRefsSystem/ProjectM.Network.<>c__DisplayClass_CleanUpWeakRefs
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.CleanUpWeakRefsSystem/ProjectM.Network.<>c__DisplayClass_CleanUpWeakRefs <>c__DisplayClass_CleanUpWeakRefs = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.CleanUpWeakRefsSystem/ProjectM.Network.<>c__DisplayClass_CleanUpWeakRefs>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Network.CleanUpWeakRefsSystem/ProjectM.Network.<>c__DisplayClass_CleanUpWeakRefs>()
		return


