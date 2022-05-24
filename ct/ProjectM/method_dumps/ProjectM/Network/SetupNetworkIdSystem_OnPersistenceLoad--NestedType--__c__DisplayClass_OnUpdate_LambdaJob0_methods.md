Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Network.NetworkId& networkId)
		this.maxNetworkId = constant3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/<>c__DisplayClass4_0& displayClass)
		this.maxNetworkId = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/<>c__DisplayClass4_0& displayClass)
		displayClass.maxNetworkId = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Network.NetworkId networkId = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(networkId) //(NetworkId& networkId)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad componentSystem, ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SetupNetworkIdSystem_OnPersistenceLoad componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Network.RunWithoutJobSystem_00002BAB$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Network.SetupNetworkIdSystem_OnPersistenceLoad/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


