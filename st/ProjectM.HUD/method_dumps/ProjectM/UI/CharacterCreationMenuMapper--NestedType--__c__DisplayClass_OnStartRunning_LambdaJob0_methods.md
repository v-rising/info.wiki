Type: <>c__DisplayClass_OnStartRunning_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UI.CharacterCreationMenu/InitData& initData)

		.<OnStartRunning>b__50_0(entity, initData) //(Entity entity, InitData& initData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.CharacterCreationMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.UI.CharacterCreationMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.CharacterCreationMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		ProjectM.UI.CharacterCreationMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0 <>c__DisplayClass_OnStartRunning_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.CharacterCreationMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0>(jobStructPtr) //(Void* ptr)

		.<OnStartRunning>b__50_0()

		.WriteBack()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 88 = 88
		ulong local4 = 0

		ProjectM.UI.CharacterCreationMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.UI.CharacterCreationMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterCreationMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.CharacterCreationMenuMapper componentSystem)
		this.hostInstance = componentSystem


