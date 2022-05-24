Type: <>c__DisplayClass_UpdateDropItemThrowsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemThrowSystem_Destroy/ProjectM.<>c__DisplayClass_UpdateDropItemThrowsJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.DropItemThrowSystem/DropItem& dropItem, ProjectM.SpellMovement& spellMovement)
		ProjectM.PrefabGUID itemType = dropItem.ItemType

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)

		    Unity.Entities.Entity item = .Item

		    Unity.Entities.Entity entity = .Instantiate(item) //(Entity e)

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    System.Int32 int32 = .Add()

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]

		    System.Int32 int322 = .Add()

		    .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		    [instruction error - managed method being called is null]
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemThrowSystem_Destroy/ProjectM.<>c__DisplayClass_UpdateDropItemThrowsJob
	System.Void ReadFromDisplayClass(ProjectM.DropItemThrowSystem_Destroy/<>c__DisplayClass4_0& displayClass)
		this.itemLookupMap = constant1
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemThrowSystem_Destroy/ProjectM.<>c__DisplayClass_UpdateDropItemThrowsJob
	System.Void WriteToDisplayClass(ProjectM.DropItemThrowSystem_Destroy/<>c__DisplayClass4_0& displayClass)
		displayClass.itemLookupMap = constant1
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemThrowSystem_Destroy/ProjectM.<>c__DisplayClass_UpdateDropItemThrowsJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.DropItemThrowSystem_Destroy/ProjectM.<>c__DisplayClass_UpdateDropItemThrowsJob/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemThrowSystem_Destroy/ProjectM.<>c__DisplayClass_UpdateDropItemThrowsJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.DropItemThrowSystem_Destroy/ProjectM.<>c__DisplayClass_UpdateDropItemThrowsJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.DropItemThrowSystem/DropItem dropItem = .For(local5) //(Int32 i)

		    ProjectM.SpellMovement spellMovement = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemThrowSystem_Destroy/ProjectM.<>c__DisplayClass_UpdateDropItemThrowsJob
	System.Void ScheduleTimeInitialize(ProjectM.DropItemThrowSystem_Destroy componentSystem, ProjectM.DropItemThrowSystem_Destroy/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DropItemThrowSystem_Destroy componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemThrowSystem_Destroy/ProjectM.<>c__DisplayClass_UpdateDropItemThrowsJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DropItemThrowSystem_Destroy/ProjectM.<>c__DisplayClass_UpdateDropItemThrowsJob/ProjectM.RunWithoutJobSystem_00000BFA$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropItemThrowSystem_Destroy/ProjectM.<>c__DisplayClass_UpdateDropItemThrowsJob
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DropItemThrowSystem_Destroy/ProjectM.<>c__DisplayClass_UpdateDropItemThrowsJob <>c__DisplayClass_UpdateDropItemThrowsJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DropItemThrowSystem_Destroy/ProjectM.<>c__DisplayClass_UpdateDropItemThrowsJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.DropItemThrowSystem_Destroy/ProjectM.<>c__DisplayClass_UpdateDropItemThrowsJob>()
		return


