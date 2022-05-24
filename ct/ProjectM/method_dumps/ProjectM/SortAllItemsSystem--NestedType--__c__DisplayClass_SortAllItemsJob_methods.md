Type: <>c__DisplayClass_SortAllItemsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.SortAllItemsSystem/ProjectM.<>c__DisplayClass_SortAllItemsJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.SortAllItemsEvent& moveEvent, ProjectM.Network.FromCharacter& fromCharacter)

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)
		    ProjectM.SortAllItemsSystem <>4__this = this.<>4__this
		    Unity.Entities.Entity character = fromCharacter.Character

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean isInteractingWithInventory = ProjectM.ClientEventValidation.IsInteractingWithInventory()

		    if (isInteractingWithInventory != False)
		        ProjectM.SortAllItemsSystem <>4__this2 = this.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager
		        Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap = this.itemDataMap

		        System.Boolean boolean2 = ProjectM.InventoryUtilitiesServer.TrySortInventory()
		        ProjectM.SortAllItemsSystem <>4__this3 = this.<>4__this

		        Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		        ProjectM.EventHelperServer.SendEventResponse()
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SortAllItemsSystem/ProjectM.<>c__DisplayClass_SortAllItemsJob
	System.Void ReadFromDisplayClass(ProjectM.SortAllItemsSystem/<>c__DisplayClass4_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.SortAllItemsSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap = displayClass.itemDataMap
		this.itemDataMap = itemDataMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SortAllItemsSystem/ProjectM.<>c__DisplayClass_SortAllItemsJob
	System.Void WriteToDisplayClass(ProjectM.SortAllItemsSystem/<>c__DisplayClass4_0& displayClass)
		displayClass.networkIdToEntityMap = constant1
		ProjectM.SortAllItemsSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap = this.itemDataMap
		displayClass.itemDataMap = itemDataMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SortAllItemsSystem/ProjectM.<>c__DisplayClass_SortAllItemsJob
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.SortAllItemsSystem/ProjectM.<>c__DisplayClass_SortAllItemsJob._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.SortAllItemsSystem/ProjectM.<>c__DisplayClass_SortAllItemsJob
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.SortAllItemsSystem/ProjectM.<>c__DisplayClass_SortAllItemsJob/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SortAllItemsSystem/ProjectM.<>c__DisplayClass_SortAllItemsJob/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.Network.SortAllItemsEvent sortAllItemsEvent = .For()

		T t = .For()

		ProjectM.SortAllItemsSystem/ProjectM.<>c__DisplayClass_SortAllItemsJob <>c__DisplayClass_SortAllItemsJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SortAllItemsSystem/ProjectM.<>c__DisplayClass_SortAllItemsJob>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_SortAllItemsJob.OriginalLambdaBody()

		.WriteBack()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SortAllItemsSystem/ProjectM.<>c__DisplayClass_SortAllItemsJob
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.SortAllItemsSystem/ProjectM.<>c__DisplayClass_SortAllItemsJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_moveEvent._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.SortAllItemsSystem/ProjectM.<>c__DisplayClass_SortAllItemsJob._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SortAllItemsSystem/ProjectM.<>c__DisplayClass_SortAllItemsJob
	System.Void ScheduleTimeInitialize(ProjectM.SortAllItemsSystem componentSystem, ProjectM.SortAllItemsSystem/<>c__DisplayClass4_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.SortAllItemsSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap = displayClass.itemDataMap
		this.itemDataMap = itemDataMap
		return


