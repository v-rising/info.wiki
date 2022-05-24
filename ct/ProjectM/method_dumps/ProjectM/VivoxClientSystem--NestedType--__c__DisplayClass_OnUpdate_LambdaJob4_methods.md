Type: <>c__DisplayClass_OnUpdate_LambdaJob4


	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.VivoxServerChannelEvent& channelEvent)

		.<OnUpdate>b__43_4(entity, channelEvent) //(Entity entity, VivoxServerChannelEvent& channelEvent)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.VivoxClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.VivoxClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.VivoxClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		ProjectM.VivoxClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4 <>c__DisplayClass_OnUpdate_LambdaJob4 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.VivoxClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4>(jobStructPtr) //(Void* ptr)

		.<OnUpdate>b__43_4()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 88 = 88
		ulong local4 = 0

		ProjectM.VivoxClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.VivoxClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxClientSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4
	System.Void ScheduleTimeInitialize(ProjectM.VivoxClientSystem componentSystem)
		this.hostInstance = componentSystem


