Type: <>c__DisplayClass_GiveEvent_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_GiveEvent_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.User& user, ProjectM.Controller& controller)
		ulong local4 = 0

		if (constant7 == constant6)
		    ProjectM.PrefabGUID prefabGuidHash = this.prefabGuidHash
		    System.Int32 amount = this.amount

		    System.String string = System.String.Format()

		    UnityEngine.Debug.Log(string) //(Object message)
		    ProjectM.DebugEventsSystem <>4__this = this.<>4__this
		      = controller.

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager
		    ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = gameDataSystem.<ItemHashLookupMap>k__BackingField
		    System.Int32 amount2 = this.amount

		    System.Boolean boolean = ProjectM.InventoryUtilitiesServer.TryAddOrEquipItem()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_GiveEvent_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.DebugEventsSystem/<>c__DisplayClass38_0& displayClass)
		this.fromUserIndex = constant1
		ProjectM.PrefabGUID prefabGuidHash = displayClass.prefabGuidHash
		this.prefabGuidHash = prefabGuidHash
		System.Int32 amount = displayClass.amount
		this.amount = amount
		ProjectM.DebugEventsSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		ProjectM.GameDataSystem gameDataSystem = displayClass.gameDataSystem
		this.gameDataSystem = gameDataSystem



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_GiveEvent_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.DebugEventsSystem/<>c__DisplayClass38_0& displayClass)
		displayClass.fromUserIndex = constant1
		ProjectM.PrefabGUID prefabGuidHash = this.prefabGuidHash
		displayClass.prefabGuidHash = prefabGuidHash
		System.Int32 amount = this.amount
		displayClass.amount = amount
		ProjectM.DebugEventsSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem
		displayClass.gameDataSystem = gameDataSystem



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_GiveEvent_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_GiveEvent_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_GiveEvent_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local4 = 0

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_GiveEvent_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_GiveEvent_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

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

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_GiveEvent_LambdaJob0 <>c__DisplayClass_GiveEvent_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_GiveEvent_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_GiveEvent_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_GiveEvent_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_GiveEvent_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_user._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_GiveEvent_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_GiveEvent_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.DebugEventsSystem componentSystem, ProjectM.DebugEventsSystem/<>c__DisplayClass38_0& displayClass)
		this.fromUserIndex = constant1
		ProjectM.PrefabGUID prefabGuidHash = displayClass.prefabGuidHash
		this.prefabGuidHash = prefabGuidHash
		System.Int32 amount = displayClass.amount
		this.amount = amount
		ProjectM.DebugEventsSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		ProjectM.GameDataSystem gameDataSystem = displayClass.gameDataSystem
		this.gameDataSystem = gameDataSystem


