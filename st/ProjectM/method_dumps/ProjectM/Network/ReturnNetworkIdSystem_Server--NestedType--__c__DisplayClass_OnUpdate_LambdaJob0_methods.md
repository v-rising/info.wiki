Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReturnNetworkIdSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.NetworkId& networkId)

		[instruction error - managed method being called is null]

		if (NetworkId == 0)
		    Unity.Collections.NativeList`1<System.Byte> idGenerations = this.idGenerations
		    Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkMap = this.networkMap

		    Unity.Collections.NativeArray`1<T> nativeArray = Unity.Collections.NativeList`1.op_Implicit()
		    Unity.Collections.NativeQueue`1<System.Int32> freeIds = this.freeIds

		    ProjectM.Network.SetupNetworkIdSystem.ReturnNetworkId()
		    ulong local14 = 0
		    networkId.Index = local14
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReturnNetworkIdSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Network.ReturnNetworkIdSystem_Server/<>c__DisplayClass4_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkMap = displayClass.networkMap
		this.networkMap = networkMap
		this.entityManager = constant1
		Unity.Collections.NativeList`1<System.Byte> idGenerations = displayClass.idGenerations
		this.idGenerations = idGenerations
		Unity.Collections.NativeQueue`1<System.Int32> freeIds = displayClass.freeIds
		this.freeIds = freeIds
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReturnNetworkIdSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Network.ReturnNetworkIdSystem_Server/<>c__DisplayClass4_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkMap = this.networkMap
		displayClass.networkMap = networkMap
		displayClass.entityManager = constant1
		Unity.Collections.NativeList`1<System.Byte> idGenerations = this.idGenerations
		displayClass.idGenerations = idGenerations
		Unity.Collections.NativeQueue`1<System.Int32> freeIds = this.freeIds
		displayClass.freeIds = freeIds
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReturnNetworkIdSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Network.ReturnNetworkIdSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReturnNetworkIdSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.ReturnNetworkIdSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.NetworkId networkId = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReturnNetworkIdSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Network.ReturnNetworkIdSystem_Server componentSystem, ProjectM.Network.ReturnNetworkIdSystem_Server/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ReturnNetworkIdSystem_Server componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReturnNetworkIdSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.ReturnNetworkIdSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Network.RunWithoutJobSystem_00002BA5$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.ReturnNetworkIdSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.ReturnNetworkIdSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.ReturnNetworkIdSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Network.ReturnNetworkIdSystem_Server/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


