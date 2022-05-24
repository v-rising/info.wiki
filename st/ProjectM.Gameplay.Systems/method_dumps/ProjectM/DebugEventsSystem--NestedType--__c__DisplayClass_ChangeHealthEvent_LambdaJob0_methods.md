Type: <>c__DisplayClass_ChangeHealthEvent_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeHealthEvent_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.User& user, ProjectM.Controller& controller)

		if (constant2 == constant1)
		      = controller.
		    ulong local4 = 0

		    [instruction error - managed method being called is null]
		    ProjectM.DebugEventsSystem <>4__this = this.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager
		    ulong local8 = 0

		    Unity.Entities.Entity entity = ProjectM.StatChangeEvent.CreateStatChangeEvent()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeHealthEvent_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.DebugEventsSystem/<>c__DisplayClass42_0& displayClass)
		this.fromUserIndex = constant1
		ProjectM.DebugEventsSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		System.Int32 amount = displayClass.amount
		this.amount = amount
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeHealthEvent_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.DebugEventsSystem/<>c__DisplayClass42_0& displayClass)
		displayClass.fromUserIndex = constant1
		ProjectM.DebugEventsSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		System.Int32 amount = this.amount
		displayClass.amount = amount
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeHealthEvent_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeHealthEvent_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeHealthEvent_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local4 = 0

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeHealthEvent_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeHealthEvent_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()

		T t2 = .For()

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeHealthEvent_LambdaJob0 <>c__DisplayClass_ChangeHealthEvent_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeHealthEvent_LambdaJob0>(jobStructPtr) //(Void* ptr)

		if (jobStructPtr == constant22)
		    ulong local13 = 0

		    [instruction error - managed method being called is null]
		    ProjectM.DebugEventsSystem <>4__this = <>c__DisplayClass_ChangeHealthEvent_LambdaJob0.<>4__this
		    System.Int32 local15 = <>c__DisplayClass_ChangeHealthEvent_LambdaJob0.fromUserIndex

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager
		    ulong local18 = 0

		    Unity.Entities.Entity entity = ProjectM.StatChangeEvent.CreateStatChangeEvent()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeHealthEvent_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeHealthEvent_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_user._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeHealthEvent_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeHealthEvent_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.DebugEventsSystem componentSystem, ProjectM.DebugEventsSystem/<>c__DisplayClass42_0& displayClass)
		this.fromUserIndex = constant1
		ProjectM.DebugEventsSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		System.Int32 amount = displayClass.amount
		this.amount = amount
		return


