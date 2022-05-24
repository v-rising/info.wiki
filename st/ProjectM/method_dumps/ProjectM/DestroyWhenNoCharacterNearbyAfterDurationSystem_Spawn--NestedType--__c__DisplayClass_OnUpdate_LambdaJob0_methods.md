Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyWhenNoCharacterNearbyAfterDurationSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.DestroyWhenNoCharacterNearbyAfterDuration& checkData)
		ulong local2 = 0
		System.Single randomAdditionalDuration = checkData.RandomAdditionalDuration

		if (randomAdditionalDuration > local2)
		    Unity.Mathematics.Random rand = this.rand
		    System.UInt32 local5 = rand.state
		    this.rand = local5
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyWhenNoCharacterNearbyAfterDurationSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.DestroyWhenNoCharacterNearbyAfterDurationSystem_Spawn/<>c__DisplayClass2_0& displayClass)
		this.elapsedTime = constant1
		Unity.Mathematics.Random rand = displayClass.rand
		this.rand = rand
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyWhenNoCharacterNearbyAfterDurationSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.DestroyWhenNoCharacterNearbyAfterDurationSystem_Spawn/<>c__DisplayClass2_0& displayClass)
		displayClass.elapsedTime = constant1
		Unity.Mathematics.Random rand = this.rand
		displayClass.rand = rand
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyWhenNoCharacterNearbyAfterDurationSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.DestroyWhenNoCharacterNearbyAfterDurationSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyWhenNoCharacterNearbyAfterDurationSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.DestroyWhenNoCharacterNearbyAfterDurationSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.DestroyWhenNoCharacterNearbyAfterDuration destroyWhenNoCharacterNearbyAfterDuration = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(destroyWhenNoCharacterNearbyAfterDuration) //(DestroyWhenNoCharacterNearbyAfterDuration& checkData)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyWhenNoCharacterNearbyAfterDurationSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.DestroyWhenNoCharacterNearbyAfterDurationSystem_Spawn componentSystem, ProjectM.DestroyWhenNoCharacterNearbyAfterDurationSystem_Spawn/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DestroyWhenNoCharacterNearbyAfterDurationSystem_Spawn componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyWhenNoCharacterNearbyAfterDurationSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DestroyWhenNoCharacterNearbyAfterDurationSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000B5D$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyWhenNoCharacterNearbyAfterDurationSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DestroyWhenNoCharacterNearbyAfterDurationSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DestroyWhenNoCharacterNearbyAfterDurationSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.DestroyWhenNoCharacterNearbyAfterDurationSystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


