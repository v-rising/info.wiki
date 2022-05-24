Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnerReactSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UnitSpawnHandler& unitSpawn)
		  = unitSpawn.

		System.Boolean boolean = this.Exists()

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.SpawnedUnitsBuffer> buffer = .GetBuffer<ProjectM.SpawnedUnitsBuffer>()

		    [instruction error - managed method being called is null]
		    System.Int32 m_InternalCapacity = buffer.m_InternalCapacity

		    System.Int32 int32 = .Add()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnerReactSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UnitSpawnerReactSystem/<>c__DisplayClass1_0& displayClass)
		this.entityManager = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnerReactSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UnitSpawnerReactSystem/<>c__DisplayClass1_0& displayClass)
		displayClass.entityManager = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnerReactSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UnitSpawnerReactSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnerReactSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UnitSpawnerReactSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.UnitSpawnHandler unitSpawnHandler = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnerReactSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UnitSpawnerReactSystem componentSystem, ProjectM.UnitSpawnerReactSystem/<>c__DisplayClass1_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UnitSpawnerReactSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass1_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnerReactSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UnitSpawnerReactSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_0000117B$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnitSpawnerReactSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UnitSpawnerReactSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UnitSpawnerReactSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UnitSpawnerReactSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


