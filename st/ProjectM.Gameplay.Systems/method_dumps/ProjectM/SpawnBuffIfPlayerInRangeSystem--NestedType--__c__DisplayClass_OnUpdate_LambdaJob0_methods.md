Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnBuffIfPlayerInRangeSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation, ProjectM.SpawnBuffIfPlayerInRange& spawnBuffIfPlayerInRange)
		  = translation.
		ulong local4 = 0
		Unity.Collections.NativeList`1<System.Int32> userList = this.userList

		System.Boolean boolean = this.TryGetDistanceSqToClosestUser()

		if (boolean != False)

		    System.Boolean boolean2 = .TryGetValue()

		    if (boolean2 != False)
		        ulong local10 = 0
		        System.Int32 2 = 2

		        System.Boolean boolean3 = ProjectM.BuffUtility.TrySpawnBuff()

		        if (boolean3 != False)

		            ProjectM.SpawnUtility.DisableSpawned()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnBuffIfPlayerInRangeSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.SpawnBuffIfPlayerInRangeSystem/<>c__DisplayClass3_0& displayClass)
		  = displayClass.
		this.userActivityGrid = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		this. = constant1
		Unity.Collections.NativeList`1<System.Int32> userList = displayClass.userList
		this.userList = userList
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		System.Int64 local5 = 2
		this.getBuffComponentFuncs = commandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = commandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = commandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = commandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = commandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = commandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = commandBuffer
		this.getBuffComponentFuncs = 
		this.getBuffComponentFuncs = commandBuffer
		this.getBuffComponentFuncs = local5
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnBuffIfPlayerInRangeSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.SpawnBuffIfPlayerInRangeSystem/<>c__DisplayClass3_0& displayClass)
		  = this.
		displayClass.userActivityGrid = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		displayClass. = constant1
		Unity.Collections.NativeList`1<System.Int32> userList = this.userList
		displayClass.userList = userList
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		System.Int64 local5 = 2
		displayClass.commandBuffer = commandBuffer
		displayClass.getBuffComponentFuncs = commandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = commandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = commandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = commandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = commandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = commandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = commandBuffer
		displayClass.getBuffComponentFuncs = 
		displayClass.getBuffComponentFuncs = commandBuffer
		displayClass.getBuffComponentFuncs = local5
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnBuffIfPlayerInRangeSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.SpawnBuffIfPlayerInRangeSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnBuffIfPlayerInRangeSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.SpawnBuffIfPlayerInRangeSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.SpawnBuffIfPlayerInRange spawnBuffIfPlayerInRange = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnBuffIfPlayerInRangeSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.SpawnBuffIfPlayerInRangeSystem componentSystem, ProjectM.SpawnBuffIfPlayerInRangeSystem/<>c__DisplayClass3_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SpawnBuffIfPlayerInRangeSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass3_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnBuffIfPlayerInRangeSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.SpawnBuffIfPlayerInRangeSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SpawnBuffIfPlayerInRangeSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.SpawnBuffIfPlayerInRangeSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


