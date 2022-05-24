Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UI.ToggleChatEvent& evt)

		if (constant1 != 0)
		    ProjectM.UI.ClientChatSystem <>4__this = this.<>4__this

		    if (<>4__this._CurrentState != 2)
		        this.newState = 3
		    else
		        ProjectM.UI.ClientChatSystem <>4__this2 = this.<>4__this
		        this.newState = 1

		        <>4__this2.CreateSingleton()
		        ProjectM.UI.ClientChatSystem <>4__this3 = this.<>4__this
		    endif
            

		    Unity.Entities.EntityManager entityManager = <>4__this3.EntityManager

		    .DestroyEntity(entity) //(Entity entity)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.UI.ClientChatSystem/<>c__DisplayClass24_0 displayClass)
		System.Boolean currentlyActive = displayClass.currentlyActive
		this.currentlyActive = currentlyActive
		ProjectM.UI.ClientChatSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		ProjectM.UI.ChatWindowState newState = displayClass.newState
		this.newState = newState
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.UI.ClientChatSystem/<>c__DisplayClass24_0 displayClass)
		displayClass.currentlyActive = constant2
		ProjectM.UI.ClientChatSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		ProjectM.UI.ChatWindowState newState = this.newState
		displayClass.newState = newState
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.UI.ToggleChatEvent toggleChatEvent = .For()

		ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobStructPtr) //(Void* ptr)

		if (constant12 != 0)
		    ProjectM.UI.ClientChatSystem <>4__this = <>c__DisplayClass_OnUpdate_LambdaJob1.<>4__this

		    if (<>4__this._CurrentState != 2)
		        <>c__DisplayClass_OnUpdate_LambdaJob1.newState = 3
		    else
		        ProjectM.UI.ClientChatSystem <>4__this2 = <>c__DisplayClass_OnUpdate_LambdaJob1.<>4__this
		        <>c__DisplayClass_OnUpdate_LambdaJob1.newState = 1

		        <>4__this2.CreateSingleton()
		        ProjectM.UI.ClientChatSystem <>4__this3 = <>c__DisplayClass_OnUpdate_LambdaJob1.<>4__this
		    endif
            

		    Unity.Entities.EntityManager entityManager = <>4__this3.EntityManager

		    .DestroyEntity()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 88 = 88
		ulong local4 = 0

		ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ClientChatSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.UI.ClientChatSystem componentSystem, ProjectM.UI.ClientChatSystem/<>c__DisplayClass24_0 displayClass)
		System.Boolean currentlyActive = displayClass.currentlyActive
		this.currentlyActive = currentlyActive
		ProjectM.UI.ClientChatSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		ProjectM.UI.ChatWindowState newState = displayClass.newState
		this.newState = newState
		return
		throw new System.NullReferenceException()


