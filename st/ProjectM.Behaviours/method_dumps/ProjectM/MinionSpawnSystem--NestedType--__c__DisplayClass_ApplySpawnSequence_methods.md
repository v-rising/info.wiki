Type: <>c__DisplayClass_ApplySpawnSequence


	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnSequence
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, ProjectM.Minion& minion)
		ulong local5 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (NetworkedEntity == 0)
		    Unity.Entities.Entity networkedSequencePrefab = this.networkedSequencePrefab

		    Unity.Entities.Entity entity = this.Instantiate(networkedSequencePrefab) //(Entity e)
		    ulong local10 = 0

		    [instruction error - managed method being called is null]
		      = local10.

		    this.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]
		      = translation.

		    this.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    this.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnSequence
	System.Void ReadFromDisplayClass(ProjectM.MinionSpawnSystem/<>c__DisplayClass4_0& displayClass)
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		Unity.Entities.Entity networkedSequencePrefab = displayClass.networkedSequencePrefab
		this.networkedSequencePrefab = networkedSequencePrefab
		this.spawnCommandBuffer = spawnCommandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnSequence
	System.Void WriteToDisplayClass(ProjectM.MinionSpawnSystem/<>c__DisplayClass4_0& displayClass)
		Unity.Entities.Entity networkedSequencePrefab = this.networkedSequencePrefab
		displayClass.networkedSequencePrefab = networkedSequencePrefab
		displayClass.spawnCommandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnSequence
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnSequence/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Rotation> runtime_rotation = runtimes.runtime_rotation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnSequence
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnSequence/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    ProjectM.Minion minion = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnSequence
	System.Void ScheduleTimeInitialize(ProjectM.MinionSpawnSystem componentSystem, ProjectM.MinionSpawnSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(MinionSpawnSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnSequence
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnSequence/ProjectM.RunWithoutJobSystem_0000018C$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnSequence
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnSequence <>c__DisplayClass_ApplySpawnSequence = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnSequence>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.MinionSpawnSystem/ProjectM.<>c__DisplayClass_ApplySpawnSequence>()
		return


