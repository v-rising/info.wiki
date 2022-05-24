Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.FeedableInventorySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.FeedableInventory& feedableInventory)

		Unity.Entities.Entity item = this.Item

		Unity.Entities.Entity entity = .Instantiate(item) //(Entity e)
		ulong local9 = 0

		..ctor(entity) //(Entity parent)

		.AddComponent<ProjectM.Attach>(entity, local9) //(Entity e, T component)

		[instruction error - managed method being called is null]
		  = entity.

		Unity.Entities.DynamicBuffer`1<ProjectM.Restricted_InventoryBuffer> dynamicBuffer = .SetBuffer<ProjectM.Restricted_InventoryBuffer>()
		ulong local12 = 0

		T item2 = .Item
		  = .

		if (item2 > 0)
		    ulong local14 = 0
		    ProjectM.PrefabGUID requiredItemType = feedableInventory.RequiredItemType

		    System.Int32 int32 = .Add()
		    local12 += 1

		    T item3 = .Item
		      = .
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.StartItemBuffer> dynamicBuffer2 = .AddBuffer<ProjectM.StartItemBuffer>()
		ProjectM.PrefabGUID requiredItemType2 = feedableInventory.RequiredItemType

		System.Int32 int322 = .Add()

		.SetComponent<ProjectM.FeedableInventory>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FeedableInventorySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.FeedableInventorySystem_Spawn/<>c__DisplayClass2_0& displayClass)
		this.prefabLookupMap = constant1
		Unity.Entities.EntityCommandBuffer commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FeedableInventorySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.FeedableInventorySystem_Spawn/<>c__DisplayClass2_0& displayClass)
		displayClass.prefabLookupMap = constant1
		Unity.Entities.EntityCommandBuffer commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FeedableInventorySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.FeedableInventorySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FeedableInventorySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.FeedableInventorySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.FeedableInventory feedableInventory = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FeedableInventorySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.FeedableInventorySystem_Spawn componentSystem, ProjectM.FeedableInventorySystem_Spawn/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(FeedableInventorySystem_Spawn componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.InventoryOwner> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.InventoryOwner>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_InventoryOwner_0 = constant10
		this._ComponentDataFromEntity_InventoryOwner_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FeedableInventorySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.FeedableInventorySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000CFF$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FeedableInventorySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.FeedableInventorySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.FeedableInventorySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.FeedableInventorySystem_Spawn/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


