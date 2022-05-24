Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.GlobalDeathListener& listener)
		//UNKNOWN CLASS OFFSET READ HERE
		Unity.Collections.NativeArray`1<ProjectM.DeathEvent> deathEvents = this.deathEvents

		this.CallGlobalDeathFunction()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.DeathEventListenerSystem/<>c__DisplayClass11_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeArray`1<ProjectM.DeathEvent> deathEvents = displayClass.deathEvents
		this.deathEvents = deathEvents
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.DeathEventListenerSystem/<>c__DisplayClass11_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeArray`1<ProjectM.DeathEvent> deathEvents = this.deathEvents
		displayClass.deathEvents = deathEvents
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		T t = .For()
		  = .

		ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)
		//UNKNOWN CLASS OFFSET READ HERE
		Unity.Collections.NativeArray`1<ProjectM.DeathEvent> deathEvents = <>c__DisplayClass_OnUpdate_LambdaJob0.deathEvents
		System.Int32 local9 = entity.Index

		.CallGlobalDeathFunction()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 80 = 80
		ulong local4 = 0

		ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<ProjectM.GlobalDeathListener> runtime_listener = runtimes.runtime_listener
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DeathEventListenerSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.DeathEventListenerSystem componentSystem, ProjectM.DeathEventListenerSystem/<>c__DisplayClass11_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeArray`1<ProjectM.DeathEvent> deathEvents = displayClass.deathEvents
		this.deathEvents = deathEvents
		return


