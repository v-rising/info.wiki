Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ViewLocationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UI.NavigateToViewEvent& viewEvent)
		ulong local3 = 0
		System.Int32 32 = 32
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		ulong local4 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		//UNKNOWN CLASS OFFSET READ HERE

		if (constant6 != constant14)
		    local3 += 1
		     += 16
		endif
        
		ProjectM.UI.ViewLocationSystem <>4__this = this.<>4__this
		UnityEngine.GameObject _CurrentView = <>4__this._CurrentView
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_CurrentView, local8) //(Object x, Object y)

		if (boolean == False)
            goto INSN_1804B3081
        endif
		ProjectM.UI.ViewLocationSystem <>4__this2 = this.<>4__this
		UnityEngine.GameObject _CurrentView2 = <>4__this2._CurrentView

		UnityEngine.Object.Destroy(_CurrentView2) //(Object obj)

		INSN_1804B3081:
		ulong local14 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality(local3, local14) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_1804B30DF
        endif
		ProjectM.UI.ViewLocationSystem <>4__this3 = this.<>4__this
		//UNKNOWN CLASS OFFSET READ HERE

		UnityEngine.GameObject gameObject = StunShared.UI.UIHelper.InstantiateGameObjectUnderAnchor()
		<>4__this3._CurrentView = gameObject

		INSN_1804B30DF:
		ProjectM.UI.ViewLocationSystem <>4__this4 = this.<>4__this
		<>4__this4.<CurrentViewLocation>k__BackingField = constant41
		ProjectM.UI.ViewLocationSystem <>4__this5 = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this5.EntityManager

		.DestroyEntity(entity) //(Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ViewLocationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.UI.ViewLocationSystem/<>c__DisplayClass7_0& displayClass)
		this.canvasBase = constant1
		ProjectM.UI.ViewLocationSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ViewLocationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.UI.ViewLocationSystem/<>c__DisplayClass7_0& displayClass)
		displayClass.canvasBase = constant1
		ProjectM.UI.ViewLocationSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ViewLocationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ViewLocationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ViewLocationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.UI.ViewLocationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ViewLocationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		ProjectM.UI.ViewLocationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ViewLocationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob1.OriginalLambdaBody()

		.WriteBack(entity, local3, local3) //(Entity entity, T& lambdaComponent, T& originalComponent)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ViewLocationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 88 = 88
		ulong local4 = 0

		ProjectM.UI.ViewLocationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.UI.ViewLocationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ViewLocationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.UI.ViewLocationSystem componentSystem, ProjectM.UI.ViewLocationSystem/<>c__DisplayClass7_0& displayClass)
		this.canvasBase = constant1
		ProjectM.UI.ViewLocationSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this


