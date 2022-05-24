Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UpdatePrisonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.CastleWorkstation& castleWorkstation, ProjectM.EditableTileModel& editableTileModel)
		ulong local5 = 0
		System.Int32 96 = 96
		ulong local8 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		ProjectM.PrisonCell componentData = .GetComponentData<ProjectM.PrisonCell>()

		System.Boolean boolean = .TryGetSyncedEntity()

		if (boolean != False)
		    ulong local15 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		endif
        

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> buffer = .GetBuffer<ProjectM.StationBonusBuffer>()

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		System.Boolean boolean2 = .HasComponent<ProjectM.CastleBuilding.CastleHeartConnection>(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_1805B5E6D
        endif

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		ProjectM.CastleBuilding.CastleHeartConnection componentData2 = .GetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>()
		  = componentData2.

		Unity.Entities.EntityManager entityManager5 = .EntityManager

		System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Pylonstation>()

		if (boolean3 == False)
            goto INSN_1805B5E6D
        endif

		System.Boolean isProcessing = entityManager5.IsProcessing

		INSN_1805B5E6D:

		Unity.Entities.EntityManager entityManager6 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> buffer2 = .GetBuffer<ProjectM.QueuedWorkstationCraftAction>()

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_1805B61F5
        endif

		T item = .Item
		  = .
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		TValue item2 = .Item
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		System.Single resourceRequirementsMultiplier = castleWorkstation.GetResourceRequirementsMultiplier()

		if (local8 == 0)
            goto INSN_1805B6DB0
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		  = castleWorkstation.

		System.Single resourceRequirementsMultiplier2 = castleWorkstation.GetResourceRequirementsMultiplier()
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean4 = castleWorkstation.HasBloodEssence()

		if (boolean4 == False)
            goto INSN_1805B6069
        endif

		if (editableTileModel.CanRepair == local5)
            goto INSN_1805B6041
        endif

		INSN_1805B6041:

		Unity.Core.TimeData time = .Time

		INSN_1805B6069:

		if (local5 == 0)
            goto INSN_1805B61C7
        endif

		Unity.Entities.EntityManager entityManager7 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer3 = .GetBuffer<ProjectM.RecipeOutputBuffer>()

		System.Int32 length2 = .Length

		System.Int32 length3 = .Length
		System.Int64 local53 = 1
		System.UInt32 local55 = local53 + 1

		..ctor()

		if (length2 <= 0)
            goto INSN_1805B6157
        endif

		ProjectM.RecipeOutputBuffer item3 = .Item
		local5 += 1
		local5 += 1

		INSN_1805B6157:
		ulong local57 = 0

		Unity.Entities.EntityManager entityManager8 = .EntityManager
		//UNKNOWN CLASS OFFSET READ HERE
		  = local57.

		System.Boolean boolean5 = ProjectM.InventoryUtilities.HasFreeStackSpaceForItems()

		if (boolean5 != False)
            goto INSN_1805B6269
        endif
		System.Int64 local60 = 1

		INSN_1805B61C7:

		entityManager8.set_Item()

		INSN_1805B61F5:
		return

		INSN_1805B6269:
		ulong local62 = 0

		Unity.Entities.Entity item4 = .Item

		Unity.Entities.EntityManager entityManager9 = .EntityManager

		System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.DealDamageToPrisoner>()

		if (boolean6 != False)
            goto INSN_1805B679F
        endif

		Unity.Entities.EntityManager entityManager10 = .EntityManager

		System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.FeedPrisoner>()

		if (boolean7 == False)
            goto INSN_1805B652B
        endif
		ulong local70 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()

		Unity.Entities.EntityManager entityManager11 = .EntityManager

		T componentData3 = .GetComponentData<ProjectM.Health>()
		  = .

		Unity.Entities.EntityManager entityManager12 = .EntityManager

		[instruction error - managed method being called is null]
		ulong local78 = 0

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity = ProjectM.StatChangeEvent.CreateStatChangeEvent()
		ulong local81 = 0

		Unity.Mathematics.Random random2 = ProjectM.RandomHelper.Create()
		ulong local83 = 0

		Unity.Entities.EntityManager entityManager13 = .EntityManager

		ProjectM.Torture componentData4 = .GetComponentData<ProjectM.Torture>(local83) //(Entity entity)

		Unity.Entities.EntityManager entityManager14 = .EntityManager

		.SetComponentData<ProjectM.Torture>()

		Unity.Entities.EntityManager entityManager15 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer4 = .GetBuffer<ProjectM.RecipeOutputBuffer>()

		INSN_1805B652B:
		ulong local91 = 0

		Unity.Entities.EntityManager entityManager16 = .EntityManager
		//UNKNOWN CLASS OFFSET READ HERE
		  = local91.
		Unity.Entities.EntityDataAccess* local93 = entityManager12.m_EntityDataAccess

		System.Boolean boolean8 = ProjectM.InventoryUtilitiesServer.TryAddItem()
		ulong local95 = 0

		[instruction error - managed method being called is null]
		ulong local96 = 0

		[instruction error - managed method being called is null]

		if (boolean8 == False)
            goto INSN_1805B66D7
        endif
		ulong local97 = 0

		Unity.Entities.EntityManager entityManager17 = .EntityManager

		System.Boolean boolean9 = EntityManagerExtensions.TryGetComponentData<ProjectM.StoredBlood>(entityManager17, local97, local96) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean9 == False)
            goto INSN_1805B66D7
        endif

		Unity.Entities.EntityManager entityManager18 = .EntityManager

		ProjectM.BloodConsumeSource componentData5 = .GetComponentData<ProjectM.BloodConsumeSource>()
		ulong local105 = 0

		Unity.Entities.EntityManager entityManager19 = .EntityManager

		.SetComponentData<ProjectM.StoredBlood>(local105, local96) //(Entity entity, T componentData)

		INSN_1805B66D7:

		Unity.Entities.EntityManager entityManager20 = .EntityManager
		System.Int64 local109 = 1
		Unity.Entities.ComponentType[] local110 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ProgressAchievementEventV2>()
		ulong local112 = 0
		local110[0] = componentType

		Unity.Entities.Entity entity2 = .CreateEntity(local110) //(ComponentType[] types)

		Unity.Entities.EntityManager entityManager21 = .EntityManager

		System.Boolean boolean10 = .AddComponentData<ProjectM.ProgressAchievementEventV2>(entity2, local112) //(Entity entity, T componentData)

		INSN_1805B679F:
		ulong local118 = 0

		Unity.Entities.EntityManager entityManager22 = .EntityManager

		ProjectM.Torture componentData6 = .GetComponentData<ProjectM.Torture>(local118) //(Entity entity)
		ulong local121 = 0

		Unity.Mathematics.Random random3 = ProjectM.RandomHelper.Create()
		ulong local123 = 0

		Unity.Mathematics.Random random4 = ProjectM.RandomHelper.Create()

		Unity.Entities.EntityManager entityManager23 = .EntityManager

		ProjectM.EntityTypeModifiers default = ProjectM.EntityTypeModifiers.Default

		Unity.Entities.Entity entity3 = ProjectM.DealDamageEvent.CreateDealDamageEvent()

		Unity.Entities.EntityManager entityManager24 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer5 = .GetBuffer<ProjectM.RecipeOutputBuffer>()

		Unity.Entities.EntityManager entityManager25 = .EntityManager

		.SetComponentData<ProjectM.Torture>()
		entityManager25 += 1
		 += 8

		Unity.Entities.EntityManager entityManager26 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> buffer6 = .GetBuffer<ProjectM.QueuedWorkstationCraftAction>()

		Unity.Entities.EntityManager entityManager27 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftActionItems> buffer7 = .GetBuffer<ProjectM.QueuedWorkstationCraftActionItems>()
		entityManager23 += local5

		System.Int32 length4 = .Length

		if (entityManager23 >= length4)
            goto INSN_1805B6B65
        endif
		Unity.Entities.EntityDataAccess* local153 = entityManager23.m_EntityDataAccess

		T item5 = .Item

		Unity.Entities.EntityManager entityManager28 = .EntityManager

		System.Boolean boolean11 = .Exists(entity2) //(Entity entity)

		if (boolean11 == False)
            goto INSN_1805B6B0D
        endif

		Unity.Entities.EntityManager entityManager29 = .EntityManager
		ulong local162 = 0

		ProjectM.Shared.DestroyUtility.Destroy(entityManager29, entity2, local162) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)

		INSN_1805B6B0D:

		Unity.Entities.EntityManager entityManager30 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftActionItems> buffer8 = .GetBuffer<ProjectM.QueuedWorkstationCraftActionItems>()
		Unity.Entities.EntityDataAccess* local166 = entityManager23.m_EntityDataAccess

		.RemoveAt()

		INSN_1805B6B65:

		System.Int32 length5 = .Length

		System.String string = System.String.Format("Index out of range when trying to remove/consume Crafting Requirements! Index: {0}, Buffer Length: {1}", buffer8, length5) //(String format, Object arg0, Object arg1)

		UnityEngine.Debug.LogError(string) //(Object message)

		if (entityManager23 >= local5)
            goto INSN_1805B6A72
        endif

		Unity.Entities.EntityManager entityManager31 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> buffer9 = .GetBuffer<ProjectM.QueuedWorkstationCraftAction>()

		System.Int32 length6 = .Length

		T item6 = .Item
		  = .
		item6 -= castleWorkstation

		.set_Item(length6, length6) //(Int32 index, T value)

		Unity.Entities.EntityManager entityManager32 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> buffer10 = .GetBuffer<ProjectM.QueuedWorkstationCraftAction>()
		ulong local179 = 0

		.RemoveAt(local179) //(Int32 index)

		Unity.Entities.EntityManager entityManager33 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> buffer11 = .GetBuffer<ProjectM.QueuedWorkstationCraftAction>()



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdatePrisonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UpdatePrisonSystem/<>c__DisplayClass4_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemHashLookupMap = displayClass.itemHashLookupMap
		this.itemHashLookupMap = itemHashLookupMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdatePrisonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UpdatePrisonSystem/<>c__DisplayClass4_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemHashLookupMap = this.itemHashLookupMap
		displayClass.itemHashLookupMap = itemHashLookupMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdatePrisonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UpdatePrisonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdatePrisonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.UpdatePrisonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UpdatePrisonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		T t2 = .For()
		  = .
		  = .

		ProjectM.UpdatePrisonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UpdatePrisonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdatePrisonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.UpdatePrisonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_castleWorkstation._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.UpdatePrisonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdatePrisonSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UpdatePrisonSystem componentSystem, ProjectM.UpdatePrisonSystem/<>c__DisplayClass4_0& displayClass)
		this.<>4__this = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemHashLookupMap = displayClass.itemHashLookupMap
		this.itemHashLookupMap = itemHashLookupMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		return


