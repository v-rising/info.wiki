Type: <>c__DisplayClass_SpawnPhysicsObjectsOnDeath_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPhysicsObjectOnDeathSystem/ProjectM.<>c__DisplayClass_SpawnPhysicsObjectsOnDeath_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.SpawnPhysicsObjectOnDeath& spawnPhysicsObjectOnDeath, Unity.Transforms.LocalToWorld& localToWorld)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.PlacementDestroyData item = .Item

		    if (item == 6)
                goto INSN_181C21E94
            endif

		    if (item == 4)
                goto INSN_181C21E94
            endif
		endif
        

		System.Boolean boolean2 = this.TryGetValue()

		if (boolean2 == False)
            goto INSN_181C21E39
        endif

		Unity.Entities.Entity entity = .Instantiate()
		  = localToWorld.
		  = localToWorld.
		  = localToWorld.

		.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]

		INSN_181C21E39:

		System.String string = System.String.Format()

		UnityEngine.Debug.LogWarning(string) //(Object message)

		INSN_181C21E94:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPhysicsObjectOnDeathSystem/ProjectM.<>c__DisplayClass_SpawnPhysicsObjectsOnDeath_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.SpawnPhysicsObjectOnDeathSystem/<>c__DisplayClass7_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPhysicsObjectOnDeathSystem/ProjectM.<>c__DisplayClass_SpawnPhysicsObjectsOnDeath_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.SpawnPhysicsObjectOnDeathSystem/<>c__DisplayClass7_0& displayClass)
		displayClass.prefabLookupMap = constant1
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPhysicsObjectOnDeathSystem/ProjectM.<>c__DisplayClass_SpawnPhysicsObjectsOnDeath_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.SpawnPhysicsObjectOnDeathSystem/ProjectM.<>c__DisplayClass_SpawnPhysicsObjectsOnDeath_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPhysicsObjectOnDeathSystem/ProjectM.<>c__DisplayClass_SpawnPhysicsObjectsOnDeath_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.SpawnPhysicsObjectOnDeathSystem/ProjectM.<>c__DisplayClass_SpawnPhysicsObjectsOnDeath_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.SpawnPhysicsObjectOnDeath spawnPhysicsObjectOnDeath = .For(local5) //(Int32 i)

		    Unity.Transforms.LocalToWorld localToWorld = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPhysicsObjectOnDeathSystem/ProjectM.<>c__DisplayClass_SpawnPhysicsObjectsOnDeath_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.SpawnPhysicsObjectOnDeathSystem componentSystem, ProjectM.SpawnPhysicsObjectOnDeathSystem/<>c__DisplayClass7_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SpawnPhysicsObjectOnDeathSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PlacementDestroyData> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.PlacementDestroyData>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_PlacementDestroyData_0 = constant10
		this._ComponentDataFromEntity_PlacementDestroyData_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPhysicsObjectOnDeathSystem/ProjectM.<>c__DisplayClass_SpawnPhysicsObjectsOnDeath_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SpawnPhysicsObjectOnDeathSystem/ProjectM.<>c__DisplayClass_SpawnPhysicsObjectsOnDeath_LambdaJob0/ProjectM.RunWithoutJobSystem_000010A0$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPhysicsObjectOnDeathSystem/ProjectM.<>c__DisplayClass_SpawnPhysicsObjectsOnDeath_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SpawnPhysicsObjectOnDeathSystem/ProjectM.<>c__DisplayClass_SpawnPhysicsObjectsOnDeath_LambdaJob0 <>c__DisplayClass_SpawnPhysicsObjectsOnDeath_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SpawnPhysicsObjectOnDeathSystem/ProjectM.<>c__DisplayClass_SpawnPhysicsObjectsOnDeath_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.SpawnPhysicsObjectOnDeathSystem/ProjectM.<>c__DisplayClass_SpawnPhysicsObjectsOnDeath_LambdaJob0>()
		return


