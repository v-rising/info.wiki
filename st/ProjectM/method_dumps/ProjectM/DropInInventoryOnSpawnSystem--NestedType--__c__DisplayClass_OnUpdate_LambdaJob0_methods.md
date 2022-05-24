Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.DropInInventoryOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.DropInInventoryOnSpawn& dropInInventory, Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer>& dropTables)

		Unity.Entities.EntityManager entityManager = .EntityManager
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemDataDropGroup> itemGroupHashLookupMap = this.itemGroupHashLookupMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.DropTableData> dropTableDataHashLookupMap = this.dropTableDataHashLookupMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap = this.itemDataMap

		ProjectM.DropUtils.DropInInventory()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInInventoryOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.DropInInventoryOnSpawnSystem/<>c__DisplayClass3_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemDataDropGroup> itemGroupHashLookupMap = displayClass.itemGroupHashLookupMap
		this.itemGroupHashLookupMap = itemGroupHashLookupMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.DropTableData> dropTableDataHashLookupMap = displayClass.dropTableDataHashLookupMap
		this.dropTableDataHashLookupMap = dropTableDataHashLookupMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap = displayClass.itemDataMap
		this.itemDataMap = itemDataMap



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInInventoryOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.DropInInventoryOnSpawnSystem/<>c__DisplayClass3_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemDataDropGroup> itemGroupHashLookupMap = this.itemGroupHashLookupMap
		displayClass.itemGroupHashLookupMap = itemGroupHashLookupMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.DropTableData> dropTableDataHashLookupMap = this.dropTableDataHashLookupMap
		displayClass.dropTableDataHashLookupMap = dropTableDataHashLookupMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap = this.itemDataMap
		displayClass.itemDataMap = itemDataMap



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInInventoryOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.DropInInventoryOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInInventoryOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.DropInInventoryOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DropInInventoryOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.DropInInventoryOnSpawn dropInInventoryOnSpawn = .For()

		Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		ProjectM.DropInInventoryOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DropInInventoryOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()

		.WriteBack()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInInventoryOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 96 = 96
		ulong local4 = 0

		ProjectM.DropInInventoryOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_dropInInventory._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.DropInInventoryOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropInInventoryOnSpawnSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.DropInInventoryOnSpawnSystem componentSystem, ProjectM.DropInInventoryOnSpawnSystem/<>c__DisplayClass3_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemDataDropGroup> itemGroupHashLookupMap = displayClass.itemGroupHashLookupMap
		this.itemGroupHashLookupMap = itemGroupHashLookupMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.DropTableData> dropTableDataHashLookupMap = displayClass.dropTableDataHashLookupMap
		this.dropTableDataHashLookupMap = dropTableDataHashLookupMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap = displayClass.itemDataMap
		this.itemDataMap = itemDataMap


