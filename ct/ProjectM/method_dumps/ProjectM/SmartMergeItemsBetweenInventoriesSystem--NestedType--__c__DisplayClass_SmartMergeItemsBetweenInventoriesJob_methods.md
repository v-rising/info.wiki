Type: <>c__DisplayClass_SmartMergeItemsBetweenInventoriesJob


	Generated Pseudocode:

	Declaring Type: ProjectM.SmartMergeItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_SmartMergeItemsBetweenInventoriesJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.SmartMergeItemsBetweenInventoriesEvent& moveEvent, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local5 = 0

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = this.TryGetValue()

		    if (boolean2 != False)
		        ProjectM.SmartMergeItemsBetweenInventoriesSystem <>4__this = this.<>4__this
		        Unity.Entities.Entity character = fromCharacter.Character
		        ulong local11 = 0

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		        System.Boolean isInteractingWithInventory = ProjectM.ClientEventValidation.IsInteractingWithInventory(character, local11, entityManager) //(Entity interactor, Entity inventory, EntityManager entityManager)
		        ProjectM.SmartMergeItemsBetweenInventoriesSystem <>4__this2 = this.<>4__this
		        Unity.Entities.Entity character2 = fromCharacter.Character
		        ulong local17 = 0

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        System.Boolean isInteractingWithInventory2 = ProjectM.ClientEventValidation.IsInteractingWithInventory(character2, local17, entityManager2) //(Entity interactor, Entity inventory, EntityManager entityManager)

		        if (isInteractingWithInventory != isInteractingWithInventory2)
		            ProjectM.SmartMergeItemsBetweenInventoriesSystem <>4__this3 = this.<>4__this

		            Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		            System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Attached>()

		            if (boolean3 != False)
		                ulong local25 = 0

		                [instruction error - managed method being called is null]

		                if (boolean3 != False)
		                    ProjectM.SmartMergeItemsBetweenInventoriesSystem <>4__this4 = this.<>4__this
		                    ulong local27 = 0

		                    Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		                    System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.EditableTileModel>(entityManager4, local27, local25) //(EntityManager entityManager, Entity entity, T& component)

		                    if (boolean4 != False)
		                    else
		                        ProjectM.SmartMergeItemsBetweenInventoriesSystem <>4__this5 = this.<>4__this

		                        Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager

		                        System.Boolean boolean5 = ProjectM.InventoryUtilitiesServer.TrySmartMergeInventories()
		                    endif
                            
		                    ProjectM.SmartMergeItemsBetweenInventoriesSystem <>4__this6 = this.<>4__this

		                    Unity.Entities.EntityManager entityManager6 = <>4__this6.EntityManager

		                    ProjectM.EventHelperServer.SendEventResponse()
		                endif
                        
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SmartMergeItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_SmartMergeItemsBetweenInventoriesJob
	System.Void ReadFromDisplayClass(ProjectM.SmartMergeItemsBetweenInventoriesSystem/<>c__DisplayClass4_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.SmartMergeItemsBetweenInventoriesSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap = displayClass.itemDataMap
		this.itemDataMap = itemDataMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SmartMergeItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_SmartMergeItemsBetweenInventoriesJob
	System.Void WriteToDisplayClass(ProjectM.SmartMergeItemsBetweenInventoriesSystem/<>c__DisplayClass4_0& displayClass)
		displayClass.networkIdToEntityMap = constant1
		ProjectM.SmartMergeItemsBetweenInventoriesSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap = this.itemDataMap
		displayClass.itemDataMap = itemDataMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SmartMergeItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_SmartMergeItemsBetweenInventoriesJob
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.SmartMergeItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_SmartMergeItemsBetweenInventoriesJob._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.SmartMergeItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_SmartMergeItemsBetweenInventoriesJob
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.SmartMergeItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_SmartMergeItemsBetweenInventoriesJob/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SmartMergeItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_SmartMergeItemsBetweenInventoriesJob/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()

		T t2 = .For()

		ProjectM.SmartMergeItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_SmartMergeItemsBetweenInventoriesJob <>c__DisplayClass_SmartMergeItemsBetweenInventoriesJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SmartMergeItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_SmartMergeItemsBetweenInventoriesJob>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_SmartMergeItemsBetweenInventoriesJob.OriginalLambdaBody()

		.WriteBack()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SmartMergeItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_SmartMergeItemsBetweenInventoriesJob
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.SmartMergeItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_SmartMergeItemsBetweenInventoriesJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_moveEvent._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.SmartMergeItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_SmartMergeItemsBetweenInventoriesJob._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SmartMergeItemsBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_SmartMergeItemsBetweenInventoriesJob
	System.Void ScheduleTimeInitialize(ProjectM.SmartMergeItemsBetweenInventoriesSystem componentSystem, ProjectM.SmartMergeItemsBetweenInventoriesSystem/<>c__DisplayClass4_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.SmartMergeItemsBetweenInventoriesSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap = displayClass.itemDataMap
		this.itemDataMap = itemDataMap
		return


