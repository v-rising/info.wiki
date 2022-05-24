Type: <>c__DisplayClass_MoveItemsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.MoveItemBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveItemsJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.MoveItemBetweenInventoriesEvent& moveEvent, ProjectM.Network.FromCharacter& fromCharacter)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 toSlot = moveEvent.ToSlot

		if (toSlot == moveEvent.FromSlot)
		    ProjectM.Network.NetworkId toInventory = moveEvent.ToInventory

		    System.Boolean boolean = moveEvent.Equals(toInventory) //(NetworkId other)

		    if (boolean != False)
		        System.Int32 fromSlot = moveEvent.FromSlot
		        System.Int32 toSlot2 = moveEvent.ToSlot

		        System.String string = System.String.Format("Tried to move an item from same slot in the same inventory. FromSlot:{0} ToSlot:{1}", fromSlot, fromSlot) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.LogError(string) //(Object message)
		    else

		        System.Boolean boolean2 = this.TryGetValue()

		        if (boolean2 != False)
		            ProjectM.Network.NetworkId toInventory2 = moveEvent.ToInventory

		            System.Boolean boolean3 = this.TryGetValue(toInventory2, local4) //(TKey key, TValue& item)

		            if (boolean3 != False)
		                ProjectM.MoveItemBetweenInventoriesSystem <>4__this = this.<>4__this

		                Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		                System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.Attached>(entityManager, local4, local5) //(EntityManager entityManager, Entity entity, T& component)

		                if (boolean4 != False)

		                    [instruction error - managed method being called is null]

		                    if (boolean4 != False)
		                        ProjectM.MoveItemBetweenInventoriesSystem <>4__this2 = this.<>4__this

		                        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		                        System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.EditableTileModel>(entityManager2, local5, local5) //(EntityManager entityManager, Entity entity, T& component)

		                        if (boolean5 != False)

		                            if ( != 0)
		                            else
		                                ProjectM.MoveItemBetweenInventoriesSystem <>4__this3 = this.<>4__this

		                                Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		                                System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.EditableTileModel>(entityManager3, local4, local5) //(EntityManager entityManager, Entity entity, T& component)

		                                if (boolean6 != False)

		                                    if ( != 0)
		                                    else
		                                        Unity.Entities.Entity character = fromCharacter.Character
		                                        ProjectM.MoveItemBetweenInventoriesSystem <>4__this4 = this.<>4__this

		                                        Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		                                        System.Boolean isInteractingWithInventory = ProjectM.ClientEventValidation.IsInteractingWithInventory(character, local4, entityManager4) //(Entity interactor, Entity inventory, EntityManager entityManager)
		                                        Unity.Entities.Entity character2 = fromCharacter.Character
		                                        ProjectM.MoveItemBetweenInventoriesSystem <>4__this5 = this.<>4__this

		                                        Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager

		                                        System.Boolean isInteractingWithInventory2 = ProjectM.ClientEventValidation.IsInteractingWithInventory(character2, local4, entityManager5) //(Entity interactor, Entity inventory, EntityManager entityManager)

		                                        if (isInteractingWithInventory != isInteractingWithInventory2)
		                                            ProjectM.MoveItemBetweenInventoriesSystem <>4__this6 = this.<>4__this

		                                            Unity.Entities.EntityManager entityManager6 = <>4__this6.EntityManager
		                                            System.Int32 toSlot3 = moveEvent.ToSlot
		                                            Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap = this.itemDataMap

		                                            System.Boolean boolean7 = ProjectM.InventoryUtilitiesServer.TryMoveItem()
		                                            ProjectM.Network.ItemTransferMethod transferMethod = moveEvent.TransferMethod

		                                            if (transferMethod == constant47)
		                                                ProjectM.MoveItemBetweenInventoriesSystem <>4__this7 = this.<>4__this

		                                                Unity.Entities.EntityManager entityManager7 = <>4__this7.EntityManager

		                                                ProjectM.EventHelperServer.SendEventResponse()
		                                            else

		                                                if (transferMethod == constant50)
		                                                    ProjectM.MoveItemBetweenInventoriesSystem <>4__this8 = this.<>4__this

		                                                    Unity.Entities.EntityManager entityManager8 = <>4__this8.EntityManager
		                                                endif
                                                        
		                                            else

		                                                UnityEngine.Debug.LogException()
		                                            endif
                                                    
		                                            return
		                                            throw new System.NullReferenceException()
		                                            throw new System.NullReferenceException()
		                                            throw new System.NullReferenceException()
		                                            throw new System.NullReferenceException()
		                                            throw new System.NullReferenceException()
		                                            throw new System.NullReferenceException()
		                                            throw new System.NullReferenceException()
		                                            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveItemBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveItemsJob
	System.Void ReadFromDisplayClass(ProjectM.MoveItemBetweenInventoriesSystem/<>c__DisplayClass5_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.MoveItemBetweenInventoriesSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap = displayClass.itemDataMap
		this.itemDataMap = itemDataMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveItemBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveItemsJob
	System.Void WriteToDisplayClass(ProjectM.MoveItemBetweenInventoriesSystem/<>c__DisplayClass5_0& displayClass)
		displayClass.networkIdToEntityMap = constant1
		ProjectM.MoveItemBetweenInventoriesSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap = this.itemDataMap
		displayClass.itemDataMap = itemDataMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveItemBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveItemsJob
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.MoveItemBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveItemsJob._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveItemBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveItemsJob
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.MoveItemBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveItemsJob/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.MoveItemBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveItemsJob/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		T t2 = .For()

		ProjectM.MoveItemBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveItemsJob <>c__DisplayClass_MoveItemsJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.MoveItemBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveItemsJob>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_MoveItemsJob.OriginalLambdaBody()

		.WriteBack()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveItemBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveItemsJob
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.MoveItemBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveItemsJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_moveEvent._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.MoveItemBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveItemsJob._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MoveItemBetweenInventoriesSystem/ProjectM.<>c__DisplayClass_MoveItemsJob
	System.Void ScheduleTimeInitialize(ProjectM.MoveItemBetweenInventoriesSystem componentSystem, ProjectM.MoveItemBetweenInventoriesSystem/<>c__DisplayClass5_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.MoveItemBetweenInventoriesSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap = displayClass.itemDataMap
		this.itemDataMap = itemDataMap
		return


