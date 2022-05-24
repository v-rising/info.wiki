Type: <>c__DisplayClass_ChangeBloodEvent_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeBloodEvent_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.User& user, ProjectM.Controller& controller)
		ulong local4 = 0

		if (constant6 == constant5)
		      = controller.
		    ulong local5 = 0

		    [instruction error - managed method being called is null]
		    ProjectM.DebugEventsSystem <>4__this = this.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager
		    System.Int32 1 = 1

		    Unity.Entities.Entity entity = ProjectM.StatChangeEvent.CreateStatChangeEvent()
		    ProjectM.DebugEventsSystem <>4__this2 = this.<>4__this

		    Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		    ProjectM.BloodConsumeSource componentData = .GetComponentData<ProjectM.BloodConsumeSource>()
		    ProjectM.DebugEventsSystem <>4__this3 = this.<>4__this

		    Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager
		    System.Single quality = this.quality
		    ulong local21 = 0
		    ProjectM.PrefabGUID source = this.source

		    System.Boolean boolean = .AddComponentData<ProjectM.BloodQualityChange>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeBloodEvent_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.DebugEventsSystem/<>c__DisplayClass45_0& displayClass)
		this.fromUserIndex = constant1
		ProjectM.DebugEventsSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		System.Int32 amount = displayClass.amount
		this.amount = amount
		Unity.Entities.Entity prefabEntity = displayClass.prefabEntity
		this.prefabEntity = prefabEntity
		System.Single quality = displayClass.quality
		this.quality = quality
		ProjectM.PrefabGUID source = displayClass.source
		this.source = source
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeBloodEvent_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.DebugEventsSystem/<>c__DisplayClass45_0& displayClass)
		displayClass.fromUserIndex = constant1
		ProjectM.DebugEventsSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		System.Int32 amount = this.amount
		displayClass.amount = amount
		Unity.Entities.Entity prefabEntity = this.prefabEntity
		displayClass.prefabEntity = prefabEntity
		System.Single quality = this.quality
		displayClass.quality = quality
		ProjectM.PrefabGUID source = this.source
		displayClass.source = source
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeBloodEvent_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeBloodEvent_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeBloodEvent_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local4 = 0

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeBloodEvent_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeBloodEvent_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		T t2 = .For()
		  = .

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeBloodEvent_LambdaJob0 <>c__DisplayClass_ChangeBloodEvent_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeBloodEvent_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_ChangeBloodEvent_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeBloodEvent_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeBloodEvent_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_user._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeBloodEvent_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeBloodEvent_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.DebugEventsSystem componentSystem, ProjectM.DebugEventsSystem/<>c__DisplayClass45_0& displayClass)
		this.fromUserIndex = constant1
		ProjectM.DebugEventsSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		System.Int32 amount = displayClass.amount
		this.amount = amount
		Unity.Entities.Entity prefabEntity = displayClass.prefabEntity
		this.prefabEntity = prefabEntity
		System.Single quality = displayClass.quality
		this.quality = quality
		ProjectM.PrefabGUID source = displayClass.source
		this.source = source
		return


