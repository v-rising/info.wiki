Type: <>c__DisplayClass_StopCraftingJob


	Generated Pseudocode:

	Declaring Type: ProjectM.StopCraftingSystem/ProjectM.<>c__DisplayClass_StopCraftingJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.StopCraftItemEvent& stopCrafting, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local5 = 0

		System.Boolean boolean = this.TryGetValue()

		if (boolean != False)
		    ProjectM.StopCraftingSystem <>4__this = this.<>4__this
		    Unity.Entities.Entity character = fromCharacter.Character

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean isInteractingWithWorkstation = ProjectM.ClientEventValidation.IsInteractingWithWorkstation(character, local5, entityManager) //(Entity interactor, Entity workstation, EntityManager entityManager)

		    if (isInteractingWithWorkstation != False)
		        ProjectM.StopCraftingSystem <>4__this2 = this.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> buffer = <>4__this2.GetBuffer<ProjectM.QueuedWorkstationCraftAction>()

		        System.Int32 length = <>4__this2.Length

		        T item = <>4__this2.Item

		        [instruction error - managed method being called is null]

		        if (item != 0)
                    goto INSN_1847D6FB7
                endif
		    endif
            
		endif
        
		return

		INSN_1847D6FB7:

		T item2 = this.Item
		  = .

		this.RemoveAt()
		ProjectM.StopCraftingSystem <>4__this3 = this.<>4__this

		Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftActionItems> buffer2 = <>4__this3.GetBuffer<ProjectM.QueuedWorkstationCraftActionItems>()
		 += 

		System.Int32 length2 = <>4__this3.Length

		if ( >= length2)
            goto INSN_1847D71E7
        endif

		T item3 = <>4__this3.Item

		T item4 = <>4__this3.Item
		ProjectM.StopCraftingSystem <>4__this4 = this.<>4__this

		Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		System.Boolean boolean2 = ProjectM.InventoryUtilitiesServer.TryAddItem()

		if (boolean2 != False)
            goto INSN_1847D7199
        endif
		ProjectM.StopCraftingSystem <>4__this5 = this.<>4__this

		Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager
		  = <>4__this5.

		System.Boolean boolean3 = ProjectM.InventoryUtilitiesServer.TryAddItem()

		INSN_1847D7199:
		ProjectM.StopCraftingSystem <>4__this6 = this.<>4__this

		Unity.Entities.EntityManager entityManager6 = <>4__this6.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftActionItems> buffer3 = <>4__this6.GetBuffer<ProjectM.QueuedWorkstationCraftActionItems>()

		<>4__this6.RemoveAt()

		INSN_1847D71E7:

		System.Int32 length3 = .Length

		System.String string = System.String.Format("Index out of range when trying to refund Crafting Requirements! Index: {0}, Buffer Length: {1}", buffer3, length3) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string) //(Object message)

		if ( >= stopCrafting)
            goto INSN_1847D7050
        endif
		ProjectM.StopCraftingSystem <>4__this7 = this.<>4__this

		Unity.Entities.EntityManager entityManager7 = <>4__this7.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> buffer4 = <>4__this7.GetBuffer<ProjectM.QueuedWorkstationCraftAction>()

		System.Int32 length4 = <>4__this7.Length

		T item5 = <>4__this7.Item
		  = .
		item5 -= 

		<>4__this7.set_Item(length4, length4) //(Int32 index, T value)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StopCraftingSystem/ProjectM.<>c__DisplayClass_StopCraftingJob
	System.Void ReadFromDisplayClass(ProjectM.StopCraftingSystem/<>c__DisplayClass5_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.StopCraftingSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemHashLookupMap = displayClass.itemHashLookupMap
		this.itemHashLookupMap = itemHashLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StopCraftingSystem/ProjectM.<>c__DisplayClass_StopCraftingJob
	System.Void WriteToDisplayClass(ProjectM.StopCraftingSystem/<>c__DisplayClass5_0& displayClass)
		displayClass.networkIdToEntityMap = constant1
		ProjectM.StopCraftingSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemHashLookupMap = this.itemHashLookupMap
		displayClass.itemHashLookupMap = itemHashLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StopCraftingSystem/ProjectM.<>c__DisplayClass_StopCraftingJob
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.StopCraftingSystem/ProjectM.<>c__DisplayClass_StopCraftingJob._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.StopCraftingSystem/ProjectM.<>c__DisplayClass_StopCraftingJob
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.StopCraftingSystem/ProjectM.<>c__DisplayClass_StopCraftingJob/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.StopCraftingSystem/ProjectM.<>c__DisplayClass_StopCraftingJob/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		T t2 = .For()

		ProjectM.StopCraftingSystem/ProjectM.<>c__DisplayClass_StopCraftingJob <>c__DisplayClass_StopCraftingJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.StopCraftingSystem/ProjectM.<>c__DisplayClass_StopCraftingJob>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_StopCraftingJob.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StopCraftingSystem/ProjectM.<>c__DisplayClass_StopCraftingJob
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.StopCraftingSystem/ProjectM.<>c__DisplayClass_StopCraftingJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_stopCrafting._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.StopCraftingSystem/ProjectM.<>c__DisplayClass_StopCraftingJob._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.StopCraftingSystem/ProjectM.<>c__DisplayClass_StopCraftingJob
	System.Void ScheduleTimeInitialize(ProjectM.StopCraftingSystem componentSystem, ProjectM.StopCraftingSystem/<>c__DisplayClass5_0& displayClass)
		this.networkIdToEntityMap = constant1
		ProjectM.StopCraftingSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemHashLookupMap = displayClass.itemHashLookupMap
		this.itemHashLookupMap = itemHashLookupMap
		return


