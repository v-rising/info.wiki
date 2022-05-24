Type: <>c__DisplayClass_ContainerMenuInit


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInit
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UI.ContainerMenu container)

		.<OnStartRunning>b__21_1(entity, container) //(Entity entity, ContainerMenu container)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInit
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInit._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInit
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInit/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInit/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.UI.ContainerMenu containerMenu = .For(entity) //(Entity entity)

		ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInit <>c__DisplayClass_ContainerMenuInit = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInit>(jobStructPtr) //(Void* ptr)

		.<OnStartRunning>b__21_1()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInit
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 80 = 80
		ulong local4 = 0

		ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInit/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInit._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_ContainerMenuInit
	System.Void ScheduleTimeInitialize(ProjectM.UI.ContainerMenuMapper componentSystem)
		this.hostInstance = componentSystem


