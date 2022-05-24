Type: <>c__DisplayClass_SpawnSpawnRegionEntities


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionSpawnSystem/ProjectM.<>c__DisplayClass_SpawnSpawnRegionEntities
	System.Void OriginalLambdaBody(ProjectM.SpawnRegionSpawnSystem/SpawnEvent& spawnEvent)

		.<OnUpdate>b__4_0(spawnEvent) //(SpawnEvent& spawnEvent)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionSpawnSystem/ProjectM.<>c__DisplayClass_SpawnSpawnRegionEntities
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.SpawnRegionSpawnSystem/ProjectM.<>c__DisplayClass_SpawnSpawnRegionEntities._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionSpawnSystem/ProjectM.<>c__DisplayClass_SpawnSpawnRegionEntities
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.SpawnRegionSpawnSystem/ProjectM.<>c__DisplayClass_SpawnSpawnRegionEntities/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SpawnRegionSpawnSystem/ProjectM.<>c__DisplayClass_SpawnSpawnRegionEntities/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		T t = .For()
		  = .
		  = .

		ProjectM.SpawnRegionSpawnSystem/ProjectM.<>c__DisplayClass_SpawnSpawnRegionEntities <>c__DisplayClass_SpawnSpawnRegionEntities = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SpawnRegionSpawnSystem/ProjectM.<>c__DisplayClass_SpawnSpawnRegionEntities>(jobStructPtr) //(Void* ptr)

		.<OnUpdate>b__4_0()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionSpawnSystem/ProjectM.<>c__DisplayClass_SpawnSpawnRegionEntities
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 80 = 80
		ulong local4 = 0

		ProjectM.SpawnRegionSpawnSystem/ProjectM.<>c__DisplayClass_SpawnSpawnRegionEntities/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<ProjectM.SpawnRegionSpawnSystem/SpawnEvent> runtime_spawnEvent = runtimes.runtime_spawnEvent
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.SpawnRegionSpawnSystem/ProjectM.<>c__DisplayClass_SpawnSpawnRegionEntities._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnRegionSpawnSystem/ProjectM.<>c__DisplayClass_SpawnSpawnRegionEntities
	System.Void ScheduleTimeInitialize(ProjectM.SpawnRegionSpawnSystem componentSystem)
		this.hostInstance = componentSystem


