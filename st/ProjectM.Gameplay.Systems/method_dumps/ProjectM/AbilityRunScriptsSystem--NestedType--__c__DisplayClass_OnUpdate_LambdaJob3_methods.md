Type: <>c__DisplayClass_OnUpdate_LambdaJob3


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.AbilityCastEndedEvent& castEnded)

		.<OnUpdate>b__2_3(entity, castEnded) //(Entity entity, AbilityCastEndedEvent& castEnded)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3 <>c__DisplayClass_OnUpdate_LambdaJob3 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3>(jobStructPtr) //(Void* ptr)

		.<OnUpdate>b__2_3()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 88 = 88
		ulong local4 = 0

		ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void ScheduleTimeInitialize(ProjectM.AbilityRunScriptsSystem componentSystem)
		this.hostInstance = componentSystem


