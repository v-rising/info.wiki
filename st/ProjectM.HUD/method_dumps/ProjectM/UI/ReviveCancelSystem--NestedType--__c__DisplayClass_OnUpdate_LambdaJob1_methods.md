Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReviveCancelSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Buff& buff, ProjectM.Age& age, ProjectM.LifeTime& lifetime, ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnTickAfterDelay_DataServer& delayScript)

		[instruction error - managed method being called is null]

		if ( != 0)
		    Unity.Mathematics.half reviveCancelDelay = this.reviveCancelDelay
		    System.UInt16 local8 = reviveCancelDelay.value
		    this.showHudElement = True
		    System.UInt16 local12 = reviveCancelDelay.value
		    ProjectM.UI.ReviveCancelSystem <>4__this = this.<>4__this

		    if (local12 > constant9)
                goto INSN_180672810
            endif
		    ProjectM.UI.ReviveCancelAuthoring _ReviveCancel = <>4__this._ReviveCancel
		    ProjectM.GameDataSystem _GameDataSystem = <>4__this._GameDataSystem

		    _ReviveCancel.SetData()
		    ProjectM.UI.ReviveCancelSystem <>4__this2 = this.<>4__this

		    System.Boolean isInputPressed = .IsInputPressed()

		    if (isInputPressed != False)
		        ProjectM.UI.ReviveCancelSystem <>4__this3 = this.<>4__this

		        Unity.Entities.EntityManager entityManager = <>4__this3.EntityManager
		        ulong local26 = 0

		        Unity.Entities.Entity entity = NetworkEvents.SendEvent<ProjectM.Network.GiveUpReviveEvent>(entityManager, local26) //(EntityManager entityManager, T eventData)
		    endif
            
		    return

		    INSN_180672810:

		    .SetData()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReviveCancelSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.UI.ReviveCancelSystem/<>c__DisplayClass11_1& displayClass)
		ProjectM.UI.ReviveCancelSystem/<>c__DisplayClass11_0 cS$<>8__locals1 = displayClass.CS$<>8__locals1
		this.localPlayer = 0
		this.showHudElement = constant2
		this.reviveCancelDelay = 0
		ProjectM.UI.ReviveCancelSystem/<>c__DisplayClass11_0 cS$<>8__locals12 = displayClass.CS$<>8__locals1
		this.<>4__this = cS$<>8__locals12



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReviveCancelSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.UI.ReviveCancelSystem/<>c__DisplayClass11_1& displayClass)
		displayClass.CS$<>8__locals1.localPlayer = constant1
		System.Boolean showHudElement = this.showHudElement
		displayClass.showHudElement = showHudElement
		Unity.Mathematics.half reviveCancelDelay = this.reviveCancelDelay
		displayClass.CS$<>8__locals1.reviveCancelDelay = reviveCancelDelay
		ProjectM.UI.ReviveCancelSystem <>4__this = this.<>4__this
		displayClass.CS$<>8__locals1 = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReviveCancelSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ReviveCancelSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReviveCancelSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.UI.ReviveCancelSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ReviveCancelSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()

		ProjectM.Age age = .For(entity, local3) //(Entity entity, T& originalComponent)

		ProjectM.LifeTime lifeTime = .For(entity, local3) //(Entity entity, T& originalComponent)

		T t2 = .For()
		  = .

		ProjectM.UI.ReviveCancelSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ReviveCancelSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob1.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReviveCancelSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		ulong local4 = 0

		ProjectM.UI.ReviveCancelSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_buff._typeIndex
		System.Int32 _typeIndex2 = runtimes.runtime_age._typeIndex
		System.Int32 _typeIndex3 = runtimes.runtime_lifetime._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.UI.ReviveCancelSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ReviveCancelSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.UI.ReviveCancelSystem componentSystem, ProjectM.UI.ReviveCancelSystem/<>c__DisplayClass11_1& displayClass)
		ProjectM.UI.ReviveCancelSystem/<>c__DisplayClass11_0 cS$<>8__locals1 = displayClass.CS$<>8__locals1
		this.localPlayer = 0
		this.showHudElement = constant2
		this.reviveCancelDelay = 0
		ProjectM.UI.ReviveCancelSystem/<>c__DisplayClass11_0 cS$<>8__locals12 = displayClass.CS$<>8__locals1
		this.<>4__this = cS$<>8__locals12


