Type: <>c__DisplayClass_HandleClientLoginMessages_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_HandleClientLoginMessages_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.VivoxClientEvent& clientEvent, ProjectM.Network.FromCharacter& fromCharacter)

		.<HandleClientLoginMessages>b__20_0(entity, clientEvent, fromCharacter) //(Entity entity, VivoxClientEvent& clientEvent, FromCharacter& fromCharacter)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_HandleClientLoginMessages_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_HandleClientLoginMessages_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_HandleClientLoginMessages_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_HandleClientLoginMessages_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_HandleClientLoginMessages_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.Network.VivoxClientEvent vivoxClientEvent = .For()

		T t = .For()

		ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_HandleClientLoginMessages_LambdaJob0 <>c__DisplayClass_HandleClientLoginMessages_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_HandleClientLoginMessages_LambdaJob0>(jobStructPtr) //(Void* ptr)

		.<HandleClientLoginMessages>b__20_0()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_HandleClientLoginMessages_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_HandleClientLoginMessages_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_clientEvent._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_HandleClientLoginMessages_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VivoxConnectionSystem/ProjectM.<>c__DisplayClass_HandleClientLoginMessages_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.VivoxConnectionSystem componentSystem)
		this.hostInstance = componentSystem


