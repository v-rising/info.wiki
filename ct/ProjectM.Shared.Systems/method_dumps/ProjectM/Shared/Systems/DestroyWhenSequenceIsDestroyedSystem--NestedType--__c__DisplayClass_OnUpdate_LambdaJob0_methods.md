Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.DestroyWhenSequenceIsDestroyedSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.DestroyWhenSequenceIsDestroyed& destroyData)
		ulong local3 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = .Exists()

		if (boolean != False)

		    if (local3 == 0)
                goto INSN_1827A2E80
            endif
		endif
        

		Unity.Entities.EntityManager entityManager2 = .EntityManager
		ulong local11 = 0

		ProjectM.Shared.DestroyUtility.Destroy(entityManager2, entity, local11) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)

		INSN_1827A2E80:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.DestroyWhenSequenceIsDestroyedSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Shared.Systems.DestroyWhenSequenceIsDestroyedSystem/<>c__DisplayClass0_0& displayClass)
		this.<>4__this = constant1
		System.Double time = displayClass.time
		this.time = time
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.DestroyWhenSequenceIsDestroyedSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Shared.Systems.DestroyWhenSequenceIsDestroyedSystem/<>c__DisplayClass0_0& displayClass)
		displayClass.<>4__this = constant1
		System.Double time = this.time
		displayClass.time = time
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.DestroyWhenSequenceIsDestroyedSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Shared.Systems.DestroyWhenSequenceIsDestroyedSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.DestroyWhenSequenceIsDestroyedSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.Shared.Systems.DestroyWhenSequenceIsDestroyedSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.DestroyWhenSequenceIsDestroyedSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()

		ProjectM.Shared.Systems.DestroyWhenSequenceIsDestroyedSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Shared.Systems.DestroyWhenSequenceIsDestroyedSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)
		ulong local10 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = .Exists()

		if (boolean != False)

		    if (local10 == 0)
                goto INSN_1827A43B2
            endif
		endif
        

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		ProjectM.Shared.DestroyUtility.Destroy()

		INSN_1827A43B2:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.DestroyWhenSequenceIsDestroyedSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 88 = 88
		ulong local4 = 0

		ProjectM.Shared.Systems.DestroyWhenSequenceIsDestroyedSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Shared.Systems.DestroyWhenSequenceIsDestroyedSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.DestroyWhenSequenceIsDestroyedSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Shared.Systems.DestroyWhenSequenceIsDestroyedSystem componentSystem, ProjectM.Shared.Systems.DestroyWhenSequenceIsDestroyedSystem/<>c__DisplayClass0_0& displayClass)
		this.<>4__this = constant1
		System.Double time = displayClass.time
		this.time = time
		return


