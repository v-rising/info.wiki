Type: <>c__DisplayClass_MoveAllItemsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.MoveAllItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveAllItemsJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.MoveAllItemsBetweenInventoriesEvent& moveEvent, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local4 = 0

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)
		    ProjectM.Network.NetworkId toInventory = moveEvent.ToInventory

		    System.Boolean boolean2 = this.TryGetValue(toInventory, local4) //(TKey key, TValue& item)

		    if (boolean2 != False)
		        ProjectM.MoveAllItemsBetweenInventoriesSystem <>4__this = this.<>4__this
		        Unity.Entities.Entity character = fromCharacter.Character

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		        System.Boolean isInteractingWithInventory = ProjectM.ClientEventValidation.IsInteractingWithInventory(character, local4, entityManager) //(Entity interactor, Entity inventory, EntityManager entityManager)
		        ProjectM.MoveAllItemsBetweenInventoriesSystem <>4__this2 = this.<>4__this
		        Unity.Entities.Entity character2 = fromCharacter.Character

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        System.Boolean isInteractingWithInventory2 = ProjectM.ClientEventValidation.IsInteractingWithInventory(character2, local4, entityManager2) //(Entity interactor, Entity inventory, EntityManager entityManager)

		        if (isInteractingWithInventory != isInteractingWithInventory2)
		            ProjectM.MoveAllItemsBetweenInventoriesSystem <>4__this3 = this.<>4__this

		            Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager
		            Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap = this.itemDataMap

		            System.Boolean boolean3 = ProjectM.InventoryUtilitiesServer.TryMergeInventories()
		            ProjectM.MoveAllItemsBetweenInventoriesSystem <>4__this4 = this.<>4__this

		            Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		            if (boolean3 != False)
		                System.Boolean local29 =  > local4
		            endif
                    

		            ProjectM.EventHelperServer.SendEventResponse()
		        endif
                
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveAllItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveAllItemsJob
	System.Void ReadFromDisplayClass(ProjectM.MoveAllItemsBetweenInventoriesSystem/<>c__DisplayClass4_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.MoveAllItemsBetweenInventoriesSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap = displayClass.itemDataMap
		this.itemDataMap = itemDataMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveAllItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveAllItemsJob
	System.Void WriteToDisplayClass(ProjectM.MoveAllItemsBetweenInventoriesSystem/<>c__DisplayClass4_0& displayClass)
		displayClass.networkIdToEntityMap = constant1
		ProjectM.MoveAllItemsBetweenInventoriesSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap = this.itemDataMap
		displayClass.itemDataMap = itemDataMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveAllItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveAllItemsJob
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.MoveAllItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveAllItemsJob._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveAllItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveAllItemsJob
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.MoveAllItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveAllItemsJob/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.MoveAllItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveAllItemsJob/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()

		T t2 = .For()

		ProjectM.MoveAllItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveAllItemsJob <>c__DisplayClass_MoveAllItemsJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.MoveAllItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveAllItemsJob>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_MoveAllItemsJob.OriginalLambdaBody()

		.WriteBack()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveAllItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveAllItemsJob
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.MoveAllItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveAllItemsJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_moveEvent._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.MoveAllItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveAllItemsJob._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveAllItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveAllItemsJob
	System.Void ScheduleTimeInitialize(ProjectM.MoveAllItemsBetweenInventoriesSystem componentSystem, ProjectM.MoveAllItemsBetweenInventoriesSystem/<>c__DisplayClass4_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.MoveAllItemsBetweenInventoriesSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap = displayClass.itemDataMap
		this.itemDataMap = itemDataMap
		return


