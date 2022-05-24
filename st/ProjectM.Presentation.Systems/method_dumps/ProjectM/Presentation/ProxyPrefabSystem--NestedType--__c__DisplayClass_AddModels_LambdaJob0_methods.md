Type: <>c__DisplayClass_AddModels_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPrefabSystem/ProjectM.Presentation.<>c__DisplayClass_AddModels_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.LocalToWorld& localToWorld)
		  = this.
		  = localToWorld.
		  = localToWorld.
		  = localToWorld.

		Unity.Mathematics.float3 position = .Position
		System.Single single = position.z
		System.Single closestDistanceSq = this.closestDistanceSq

		if (closestDistanceSq > constant1)
		    this.closestDistanceSq = constant1
		    this.proxyPrefabToInstantiate = entity
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPrefabSystem/ProjectM.Presentation.<>c__DisplayClass_AddModels_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Presentation.ProxyPrefabSystem/<>c__DisplayClass10_0& displayClass)
		  = displayClass.
		this. = 
		System.Single closestDistanceSq = displayClass.closestDistanceSq
		this.closestDistanceSq = closestDistanceSq
		Unity.Entities.Entity proxyPrefabToInstantiate = displayClass.proxyPrefabToInstantiate
		this.proxyPrefabToInstantiate = proxyPrefabToInstantiate
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPrefabSystem/ProjectM.Presentation.<>c__DisplayClass_AddModels_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Presentation.ProxyPrefabSystem/<>c__DisplayClass10_0& displayClass)
		  = this.
		displayClass. = 
		System.Single closestDistanceSq = this.closestDistanceSq
		displayClass.closestDistanceSq = closestDistanceSq
		Unity.Entities.Entity proxyPrefabToInstantiate = this.proxyPrefabToInstantiate
		displayClass.proxyPrefabToInstantiate = proxyPrefabToInstantiate
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPrefabSystem/ProjectM.Presentation.<>c__DisplayClass_AddModels_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/Runtime runtime = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)

		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<T> runtime2 = .PrepareToExecuteOnEntitiesIn(chunk) //(ArchetypeChunk& chunk)
		this._runtimes = runtime

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPrefabSystem/ProjectM.Presentation.<>c__DisplayClass_AddModels_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Presentation.ProxyPrefabSystem/ProjectM.Presentation.<>c__DisplayClass_AddModels_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.LocalToWorld localToWorld = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPrefabSystem/ProjectM.Presentation.<>c__DisplayClass_AddModels_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Presentation.ProxyPrefabSystem componentSystem, ProjectM.Presentation.ProxyPrefabSystem/<>c__DisplayClass10_0& displayClass)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		.ScheduleTimeInitialize(componentSystem, True) //(ComponentSystemBase jobComponentSystem, Boolean isReadOnly)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass10_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPrefabSystem/ProjectM.Presentation.<>c__DisplayClass_AddModels_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.Presentation.ProxyPrefabSystem/ProjectM.Presentation.<>c__DisplayClass_AddModels_LambdaJob0/ProjectM.Presentation.RunWithoutJobSystem_0000020D$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.ProxyPrefabSystem/ProjectM.Presentation.<>c__DisplayClass_AddModels_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.ProxyPrefabSystem/ProjectM.Presentation.<>c__DisplayClass_AddModels_LambdaJob0 <>c__DisplayClass_AddModels_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Presentation.ProxyPrefabSystem/ProjectM.Presentation.<>c__DisplayClass_AddModels_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Presentation.ProxyPrefabSystem/ProjectM.Presentation.<>c__DisplayClass_AddModels_LambdaJob0>()
		return


