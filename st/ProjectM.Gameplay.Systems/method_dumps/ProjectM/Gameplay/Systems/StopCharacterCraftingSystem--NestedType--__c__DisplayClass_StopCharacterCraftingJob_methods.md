Type: <>c__DisplayClass_StopCharacterCraftingJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.StopCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopCharacterCraftingJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.StopCharacterCraftItemEvent& stopCrafting, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> buffer = .GetBuffer<ProjectM.QueuedWorkstationCraftAction>()

		System.Int32 length = .Length

		T item = .Item

		[instruction error - managed method being called is null]

		if (item == 0)
		    return
		endif
        

		T item2 = .Item
		  = .

		.RemoveAt(length) //(Int32 index)

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftActionItems> buffer2 = .GetBuffer<ProjectM.QueuedWorkstationCraftActionItems>()
		stopCrafting += 

		System.Int32 length2 = .Length

		if (stopCrafting >= length2)
            goto INSN_180726C62
        endif

		T item3 = .Item

		T item4 = .Item

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		System.Boolean boolean = ProjectM.InventoryUtilitiesServer.TryAddItem()

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftActionItems> buffer3 = .GetBuffer<ProjectM.QueuedWorkstationCraftActionItems>()

		.RemoveAt()

		INSN_180726C62:

		System.Int32 length3 = .Length

		System.String string = System.String.Format("Index out of range when trying to refund Crafting Requirements! Index: {0}, Buffer Length: {1}", buffer3, length3) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string) //(Object message)

		if (stopCrafting >= )
            goto INSN_180726B40
        endif

		Unity.Entities.EntityManager entityManager5 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> buffer4 = .GetBuffer<ProjectM.QueuedWorkstationCraftAction>()

		System.Int32 length4 = .Length

		T item5 = .Item
		  = .
		item5 -= 

		.set_Item(length4, length4) //(Int32 index, T value)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.StopCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopCharacterCraftingJob
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.StopCharacterCraftingSystem/<>c__DisplayClass3_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemHashLookupMap = displayClass.itemHashLookupMap
		this.itemHashLookupMap = itemHashLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.StopCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopCharacterCraftingJob
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.StopCharacterCraftingSystem/<>c__DisplayClass3_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemHashLookupMap = this.itemHashLookupMap
		displayClass.itemHashLookupMap = itemHashLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.StopCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopCharacterCraftingJob
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.StopCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopCharacterCraftingJob._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.StopCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopCharacterCraftingJob
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.Gameplay.Systems.StopCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopCharacterCraftingJob/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.StopCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopCharacterCraftingJob/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.Network.StopCharacterCraftItemEvent stopCharacterCraftItemEvent = .For()

		T t = .For()

		ProjectM.Gameplay.Systems.StopCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopCharacterCraftingJob <>c__DisplayClass_StopCharacterCraftingJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.StopCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopCharacterCraftingJob>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_StopCharacterCraftingJob.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.StopCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopCharacterCraftingJob
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.Gameplay.Systems.StopCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopCharacterCraftingJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_stopCrafting._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Gameplay.Systems.StopCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopCharacterCraftingJob._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.StopCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_StopCharacterCraftingJob
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.StopCharacterCraftingSystem componentSystem, ProjectM.Gameplay.Systems.StopCharacterCraftingSystem/<>c__DisplayClass3_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemHashLookupMap = displayClass.itemHashLookupMap
		this.itemHashLookupMap = itemHashLookupMap
		return


