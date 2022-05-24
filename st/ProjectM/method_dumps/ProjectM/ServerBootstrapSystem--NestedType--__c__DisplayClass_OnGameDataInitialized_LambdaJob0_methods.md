Type: <>c__DisplayClass_OnGameDataInitialized_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnGameDataInitialized_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity userEntity)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> inactiveEntitiesToEnable = this.inactiveEntitiesToEnable

		ProjectM.ServerBootstrapSystem.GetEntitiesToEnableForInactiveCharacter()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnGameDataInitialized_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ServerBootstrapSystem/<>c__DisplayClass89_0& displayClass)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> inactiveEntitiesToEnable = displayClass.inactiveEntitiesToEnable
		this.entityManager = constant1
		this.inactiveEntitiesToEnable = inactiveEntitiesToEnable
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnGameDataInitialized_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ServerBootstrapSystem/<>c__DisplayClass89_0& displayClass)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> inactiveEntitiesToEnable = this.inactiveEntitiesToEnable
		displayClass.entityManager = constant1
		displayClass.inactiveEntitiesToEnable = inactiveEntitiesToEnable
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnGameDataInitialized_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		[instruction error - managed method being called is null]
		this._runtimes = local4

		this.IterateEntities(chunk, local4) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnGameDataInitialized_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnGameDataInitialized_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnGameDataInitialized_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ServerBootstrapSystem componentSystem, ProjectM.ServerBootstrapSystem/<>c__DisplayClass89_0& displayClass)

		[instruction error - managed method being called is null]

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass89_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnGameDataInitialized_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnGameDataInitialized_LambdaJob0/ProjectM.RunWithoutJobSystem_00000393$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnGameDataInitialized_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnGameDataInitialized_LambdaJob0 <>c__DisplayClass_OnGameDataInitialized_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnGameDataInitialized_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ServerBootstrapSystem/ProjectM.<>c__DisplayClass_OnGameDataInitialized_LambdaJob0>()
		return


