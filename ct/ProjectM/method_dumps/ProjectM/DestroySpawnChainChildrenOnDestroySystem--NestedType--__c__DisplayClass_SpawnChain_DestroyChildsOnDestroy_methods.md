Type: <>c__DisplayClass_SpawnChain_DestroyChildsOnDestroy


	Generated Pseudocode:

	Declaring Type: ProjectM.DestroySpawnChainChildrenOnDestroySystem/ProjectM.<>c__DisplayClass_SpawnChain_DestroyChildsOnDestroy
	System.Void OriginalLambdaBody(Unity.Entities.Entity spawnChain, ProjectM.SpawnChainData/ActiveChildElement& activeElement)

		.<DestroyChildsOnChainDestroy>b__3_0(spawnChain, activeElement) //(Entity spawnChain, ActiveChildElement& activeElement)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroySpawnChainChildrenOnDestroySystem/ProjectM.<>c__DisplayClass_SpawnChain_DestroyChildsOnDestroy
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DestroySpawnChainChildrenOnDestroySystem/ProjectM.<>c__DisplayClass_SpawnChain_DestroyChildsOnDestroy._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroySpawnChainChildrenOnDestroySystem/ProjectM.<>c__DisplayClass_SpawnChain_DestroyChildsOnDestroy
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.DestroySpawnChainChildrenOnDestroySystem/ProjectM.<>c__DisplayClass_SpawnChain_DestroyChildsOnDestroy/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DestroySpawnChainChildrenOnDestroySystem/ProjectM.<>c__DisplayClass_SpawnChain_DestroyChildsOnDestroy/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		ProjectM.DestroySpawnChainChildrenOnDestroySystem/ProjectM.<>c__DisplayClass_SpawnChain_DestroyChildsOnDestroy <>c__DisplayClass_SpawnChain_DestroyChildsOnDestroy = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DestroySpawnChainChildrenOnDestroySystem/ProjectM.<>c__DisplayClass_SpawnChain_DestroyChildsOnDestroy>(jobStructPtr) //(Void* ptr)

		.<DestroyChildsOnChainDestroy>b__3_0()

		.WriteBack()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroySpawnChainChildrenOnDestroySystem/ProjectM.<>c__DisplayClass_SpawnChain_DestroyChildsOnDestroy
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 88 = 88
		ulong local4 = 0

		ProjectM.DestroySpawnChainChildrenOnDestroySystem/ProjectM.<>c__DisplayClass_SpawnChain_DestroyChildsOnDestroy/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_spawnChain = runtimes.runtime_spawnChain
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.DestroySpawnChainChildrenOnDestroySystem/ProjectM.<>c__DisplayClass_SpawnChain_DestroyChildsOnDestroy._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroySpawnChainChildrenOnDestroySystem/ProjectM.<>c__DisplayClass_SpawnChain_DestroyChildsOnDestroy
	System.Void ScheduleTimeInitialize(ProjectM.DestroySpawnChainChildrenOnDestroySystem componentSystem)
		this.hostInstance = componentSystem


