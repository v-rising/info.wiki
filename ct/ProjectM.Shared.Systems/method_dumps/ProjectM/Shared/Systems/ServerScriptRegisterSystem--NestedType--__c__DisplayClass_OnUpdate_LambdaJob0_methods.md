Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServerScriptRegisterSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.Scripting.HashedTypesBuffer> hashedTypesBuffer, ProjectM.PrefabGUID& prefabGUID)

		this.Clear()

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		this.AddRange()
		ProjectM.Scripting.ServerScriptMapper scriptMapper = this.scriptMapper

		Unity.Collections.NativeArray`1<T> nativeArray2 = .AsArray()

		scriptMapper.RegisterBaseClasses()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServerScriptRegisterSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Shared.Systems.ServerScriptRegisterSystem/<>c__DisplayClass1_0& displayClass)
		this.hashedTypeCopy = constant1
		ProjectM.Scripting.ServerScriptMapper scriptMapper = displayClass.scriptMapper
		this.scriptMapper = scriptMapper



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServerScriptRegisterSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Shared.Systems.ServerScriptRegisterSystem/<>c__DisplayClass1_0& displayClass)
		displayClass.hashedTypeCopy = constant1
		ProjectM.Scripting.ServerScriptMapper scriptMapper = this.scriptMapper
		displayClass.scriptMapper = scriptMapper



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServerScriptRegisterSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Shared.Systems.ServerScriptRegisterSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServerScriptRegisterSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.Shared.Systems.ServerScriptRegisterSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.ServerScriptRegisterSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		ProjectM.PrefabGUID prefabGUID = .For()

		ProjectM.Shared.Systems.ServerScriptRegisterSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.ServerScriptRegisterSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServerScriptRegisterSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 96 = 96
		ulong local4 = 0

		ProjectM.Shared.Systems.ServerScriptRegisterSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<ProjectM.PrefabGUID> runtime_prefabGUID = runtimes.runtime_prefabGUID
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Shared.Systems.ServerScriptRegisterSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.ServerScriptRegisterSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Shared.Systems.ServerScriptRegisterSystem componentSystem, ProjectM.Shared.Systems.ServerScriptRegisterSystem/<>c__DisplayClass1_0& displayClass)
		this.hashedTypeCopy = constant1
		ProjectM.Scripting.ServerScriptMapper scriptMapper = displayClass.scriptMapper
		this.scriptMapper = scriptMapper


