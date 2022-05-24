Type: <>c__DisplayClass_OnUpdate_LambdaJob6


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob6
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.AbilityInterruptedEvent& abilityInterruptedEvent)

		.<OnUpdate>b__2_6(entity, abilityInterruptedEvent) //(Entity entity, AbilityInterruptedEvent& abilityInterruptedEvent)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob6
	static System.Void .cctor()

		if (constant1 == 0)
		endif
        
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob6._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob6
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob6/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob6/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()

		ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob6 <>c__DisplayClass_OnUpdate_LambdaJob6 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob6>(jobStructPtr) //(Void* ptr)

		.<OnUpdate>b__2_6()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob6
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 88 = 88
		ulong local4 = 0

		ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob6/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob6._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityRunScriptsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob6
	System.Void ScheduleTimeInitialize(ProjectM.AbilityRunScriptsSystem componentSystem)
		this.hostInstance = componentSystem


