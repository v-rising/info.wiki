Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.InitializeNetworkSnapshotTypeSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.PrefabGUID& prefabGUID, ProjectM.NetworkSnapshotIdentifier& snapshotIdentifier)

		System.Boolean boolean = ProjectM.Network.NetworkSnapshotUtils.TryFindMatchingSnapshot()

		if (boolean == False)
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogError(string) //(Object message)
		    return
		endif
        
		  = local5.
		ulong local11 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager
		System.Boolean isServer = this.isServer
		Unity.Entities.EntityCommandBuffer entityCommandBuffer = this.entityCommandBuffer

		System.Boolean boolean2 = ProjectM.Network.NetworkSnapshotUtils.TryAttachSnapshot(entity, local11, entityManager, entityCommandBuffer, isServer) //(Entity entity, NetworkSnapshotType snapshotType, EntityManager entityManager, EntityCommandBuffer entityCommandBuffer, Boolean isServerWorld)

		if (boolean2 == False)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.InitializeNetworkSnapshotTypeSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Network.InitializeNetworkSnapshotTypeSystem/<>c__DisplayClass2_0& displayClass)
		this.<>4__this = constant1
		Unity.Entities.EntityCommandBuffer entityCommandBuffer = displayClass.entityCommandBuffer
		System.Boolean isServer = displayClass.isServer
		this.entityCommandBuffer = entityCommandBuffer
		this.isServer = isServer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.InitializeNetworkSnapshotTypeSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Network.InitializeNetworkSnapshotTypeSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Entities.EntityCommandBuffer entityCommandBuffer = this.entityCommandBuffer
		System.Boolean isServer = this.isServer
		displayClass.entityCommandBuffer = entityCommandBuffer
		displayClass.isServer = isServer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.InitializeNetworkSnapshotTypeSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Network.InitializeNetworkSnapshotTypeSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_ManagedComponentData`1/Runtime<ProjectM.NetworkSnapshotIdentifier> runtime_snapshotIdentifier = runtimes.runtime_snapshotIdentifier
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.InitializeNetworkSnapshotTypeSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.InitializeNetworkSnapshotTypeSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.PrefabGUID prefabGUID = .For(local5) //(Int32 i)

		    ProjectM.NetworkSnapshotIdentifier networkSnapshotIdentifier = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.InitializeNetworkSnapshotTypeSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Network.InitializeNetworkSnapshotTypeSystem componentSystem, ProjectM.Network.InitializeNetworkSnapshotTypeSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(InitializeNetworkSnapshotTypeSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.InitializeNetworkSnapshotTypeSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.InitializeNetworkSnapshotTypeSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.InitializeNetworkSnapshotTypeSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Network.InitializeNetworkSnapshotTypeSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


