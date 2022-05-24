Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UnequipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.UnequipItemEvent& unequipItem, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local4 = 0

		this.Add(local4) //(T& value)
		Unity.Entities.Entity character = fromCharacter.Character

		System.Boolean isValidEquipmentType = ProjectM.Equipment.IsValidEquipmentType()

		if (isValidEquipmentType != False)
		    ulong local9 = 0

		    if ( > local9)
		        ulong local10 = 0
		        Unity.Collections.NativeArray`1<ProjectM.Buff> equipmentImpairBuffs = this.equipmentImpairBuffs

		        [instruction error - managed method being called is null]

		        if (equipmentImpairBuffs != 0)
                    goto INSN_1847CEA74
                endif
		        local9 += 1
		        local10 += 24
		    endif
            

		    System.Boolean boolean = .TryGetValue()
		    ProjectM.UnequipItemSystem <>4__this = this.<>4__this
		    Unity.Entities.Entity character2 = fromCharacter.Character

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean isInteractingWithInventory = ProjectM.ClientEventValidation.IsInteractingWithInventory(character2, character, entityManager) //(Entity interactor, Entity inventory, EntityManager entityManager)

		    if (isInteractingWithInventory == False)
                goto INSN_1847CEA6C
            endif
		    ProjectM.UnequipItemSystem <>4__this2 = this.<>4__this

		    Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equipment>()

		    if (boolean2 == False)
                goto INSN_1847CEA6C
            endif

		    ProjectM.PrefabGUID equipmentItemId = entityManager2.GetEquipmentItemId()
		    ulong local27 = 0
		    System.Int32 local28 = equipmentItemId.GuidHash

		    [instruction error - managed method being called is null]
		    System.Int32 local30 = equipmentItemId.GuidHash

		    [instruction error - managed method being called is null]

		    if (equipmentItemId != 0)
                goto INSN_1847CEA6C
            endif
		    ProjectM.UnequipItemSystem <>4__this3 = this.<>4__this
		    ProjectM.GameDataSystem _GameDataSystem = <>4__this3._GameDataSystem
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = _GameDataSystem.<ItemHashLookupMap>k__BackingField

		    ProjectM.NetworkedEntity equipmentEntity = .GetEquipmentEntity()
		    ProjectM.UnequipItemSystem <>4__this4 = this.<>4__this
		    System.Int32 version = equipmentEntity._Entity.Version

		    Unity.Entities.EntityManager entityManager3 = <>4__this4.EntityManager

		    System.Boolean boolean3 = ProjectM.EquipItemSystem.CanChangeEquipement()

		    if (boolean3 == False)
                goto INSN_1847CEA94
            endif
		    ProjectM.UnequipItemSystem <>4__this5 = this.<>4__this

		    Unity.Entities.EntityManager entityManager4 = <>4__this5.EntityManager
		    ulong local45 = 0
		    System.Int32 toSlotIndex = unequipItem.ToSlotIndex

		    System.Boolean boolean4 = ProjectM.InventoryUtilitiesServer.TryUnequipAndAddItem()

		    INSN_1847CEA6C:

		    INSN_1847CEA74:
		endif
        
		return

		INSN_1847CEA94:

		System.Int32 length = this.Length

		Unity.Entities.Entity item = this.Item

		[instruction error - managed method being called is null]

		if (item == 0)
            goto INSN_1847CEAE8
        endif

		this.RemoveAt(length) //(Int32 index)

		INSN_1847CEAE8:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UnequipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UnequipItemSystem/<>c__DisplayClass11_0& displayClass)
		this.handledEvents = constant1
		Unity.Collections.NativeArray`1<ProjectM.Buff> equipmentImpairBuffs = displayClass.equipmentImpairBuffs
		this.equipmentImpairBuffs = equipmentImpairBuffs
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = displayClass.networkIdToEntityMap
		this.networkIdToEntityMap = networkIdToEntityMap
		ProjectM.UnequipItemSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.UnequipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UnequipItemSystem/<>c__DisplayClass11_0& displayClass)
		displayClass.handledEvents = constant1
		Unity.Collections.NativeArray`1<ProjectM.Buff> equipmentImpairBuffs = this.equipmentImpairBuffs
		displayClass.equipmentImpairBuffs = equipmentImpairBuffs
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = this.networkIdToEntityMap
		displayClass.networkIdToEntityMap = networkIdToEntityMap
		ProjectM.UnequipItemSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.UnequipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UnequipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.UnequipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.UnequipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UnequipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()

		T t2 = .For()

		ProjectM.UnequipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UnequipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnequipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.UnequipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_unequipItem._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.UnequipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UnequipItemSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UnequipItemSystem componentSystem, ProjectM.UnequipItemSystem/<>c__DisplayClass11_0& displayClass)
		this.handledEvents = constant1
		Unity.Collections.NativeArray`1<ProjectM.Buff> equipmentImpairBuffs = displayClass.equipmentImpairBuffs
		this.equipmentImpairBuffs = equipmentImpairBuffs
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = displayClass.networkIdToEntityMap
		this.networkIdToEntityMap = networkIdToEntityMap
		ProjectM.UnequipItemSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this


