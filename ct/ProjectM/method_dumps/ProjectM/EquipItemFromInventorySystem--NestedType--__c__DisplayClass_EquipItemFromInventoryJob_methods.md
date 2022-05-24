Type: <>c__DisplayClass_EquipItemFromInventoryJob


	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipItemFromInventoryJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.EquipItemFromInventoryEvent& equipItem, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local5 = 0
		ulong local6 = 0

		this.Add(local6) //(T& value)

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)
		    ProjectM.EquipItemFromInventorySystem <>4__this = this.<>4__this
		    Unity.Entities.Entity character = fromCharacter.Character
		    ulong local12 = 0

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean isInteractingWithInventory = ProjectM.ClientEventValidation.IsInteractingWithInventory(character, local12, entityManager) //(Entity interactor, Entity inventory, EntityManager entityManager)

		    if (isInteractingWithInventory != False)

		        if ( > local5)
		            Unity.Entities.Entity character2 = fromCharacter.Character

		            System.Boolean boolean2 = Unity.Entities.Entity.op_Equality(character, character2) //(Entity lhs, Entity rhs)

		            if (boolean2 != False)
                        goto INSN_181C31A84
                    endif
		            local5 += 1
		            local5 += 24
		        endif
                
		        ProjectM.EquipItemFromInventorySystem <>4__this2 = this.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        System.Boolean boolean3 = ProjectM.InventoryUtilities.TryGetInventory()

		        if (boolean3 == False)
                    goto INSN_181C31A84
                endif
		        System.Int32 slotIndex = equipItem.SlotIndex
		        ProjectM.EquipItemFromInventorySystem <>4__this3 = this.<>4__this

		        Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		        System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.EquippableData>()

		        if (boolean4 == False)
                    goto INSN_181C31A84
                endif

		        if (boolean4 == True)
                    goto INSN_181C31A84
                endif
		        ProjectM.EquipItemFromInventorySystem <>4__this4 = this.<>4__this
		        ulong local31 = 0

		        Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		        System.Boolean boolean5 = .HasComponent<ProjectM.Shared.Durability>(local31) //(Entity entity)

		        if (boolean5 == False)
                    goto INSN_181C31625
                endif
		        ProjectM.EquipItemFromInventorySystem <>4__this5 = this.<>4__this

		        Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager

		        ProjectM.Shared.Durability componentData = <>4__this5.GetComponentData<ProjectM.Shared.Durability>()
		        ulong local38 = 0

		        if (local38 >= constant48)
                    goto INSN_181C31A84
                endif

		        INSN_181C31625:

		        System.Boolean isInventoryEquipped = ProjectM.EquipmentTypeExtensions.IsInventoryEquipped()

		        if (isInventoryEquipped != False)
                    goto INSN_181C31676
                endif
		        ProjectM.EquipItemFromInventorySystem <>4__this6 = this.<>4__this

		        Unity.Entities.EntityManager entityManager6 = <>4__this6.EntityManager

		        System.Boolean boolean6 = ProjectM.InventoryUtilitiesServer.TryRemoveItem()

		        if (boolean6 == False)
                    goto INSN_181C31A84
                endif

		        INSN_181C31676:
		        ProjectM.EquipItemFromInventorySystem <>4__this7 = this.<>4__this

		        Unity.Entities.EntityManager entityManager7 = <>4__this7.EntityManager

		        System.Boolean boolean7 = ProjectM.EquipItemSystem.CanChangeEquipement()

		        if (boolean7 == False)
                    goto INSN_181C31C0A
                endif
		        ProjectM.EquipItemFromInventorySystem <>4__this8 = this.<>4__this

		        Unity.Entities.EntityManager entityManager8 = <>4__this8.EntityManager

		        System.Boolean boolean8 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()

		        if (boolean8 == False)
                    goto INSN_181C31B93
                endif
		        ProjectM.EquipItemFromInventorySystem <>4__this9 = this.<>4__this

		        Unity.Entities.EntityManager entityManager9 = <>4__this9.EntityManager

		        System.Boolean boolean9 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equippable>()

		        if (boolean9 == False)
                    goto INSN_181C31B25
                endif
		        ProjectM.EquipItemFromInventorySystem <>4__this10 = this.<>4__this

		        Unity.Entities.EntityManager entityManager10 = <>4__this10.EntityManager

		        System.Boolean boolean10 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equipment>()

		        if (boolean10 == False)
                    goto INSN_181C31AB4
                endif

		        ProjectM.PrefabGUID equipmentItemId = entityManager10.GetEquipmentItemId()
		        ulong local66 = 0
		        System.Int32 local67 = equipmentItemId.GuidHash

		        [instruction error - managed method being called is null]
		        System.Int32 local69 = equipmentItemId.GuidHash

		        [instruction error - managed method being called is null]

		        if (equipmentItemId == 0)
                    goto INSN_181C31923
                endif

		        ProjectM.NetworkedEntity equipmentEntity = local67.GetEquipmentEntity()
		        ProjectM.EquipItemFromInventorySystem <>4__this11 = this.<>4__this

		        Unity.Entities.World world = <>4__this11.World

		        ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()

		        if (isInventoryEquipped != False)
                    goto INSN_181C3186C
                endif
		        ProjectM.EquipItemFromInventorySystem <>4__this12 = this.<>4__this

		        Unity.Entities.EntityManager entityManager11 = <>4__this12.EntityManager
		        System.Int32 slotIndex2 = equipItem.SlotIndex

		        <>4__this12..ctor(slotIndex2) //(T value)

		        System.Boolean boolean11 = ProjectM.InventoryUtilitiesServer.TryAddItem()

		        INSN_181C3186C:
		        ProjectM.EquipItemFromInventorySystem <>4__this13 = this.<>4__this

		        Unity.Entities.EntityManager entityManager12 = <>4__this13.EntityManager

		        System.Boolean boolean12 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equippable>()

		        if (boolean12 == False)
                    goto INSN_181C31923
                endif
		        ulong local92 = 0

		        [instruction error - managed method being called is null]
		        ulong local93 = 0

		        [instruction error - managed method being called is null]
		        ProjectM.EquipItemFromInventorySystem <>4__this14 = this.<>4__this
		          = boolean12.

		        Unity.Entities.EntityManager entityManager13 = <>4__this14.EntityManager

		        .SetComponentData<ProjectM.Equippable>(local5, local93) //(Entity entity, T componentData)

		        INSN_181C31923:
		        ulong local97 = 0

		        [instruction error - managed method being called is null]
		        ProjectM.EquipItemFromInventorySystem <>4__this15 = this.<>4__this
		          = entityManager13.
		        ulong local99 = 0

		        Unity.Entities.EntityManager entityManager14 = <>4__this15.EntityManager

		        .SetComponentData<ProjectM.Equippable>(local99, local97) //(Entity entity, T componentData)

		        .SetEquipped()
		        ProjectM.EquipItemFromInventorySystem <>4__this16 = this.<>4__this

		        Unity.Entities.EntityManager entityManager15 = <>4__this16.EntityManager
		          = entityManager15.
		        <>4__this16. = constant92
		          = entityManager15.
		        <>4__this16. = 
		          = entityManager15.
		        <>4__this16. = constant92
		          = entityManager15.
		        <>4__this16. = 
		          = entityManager15.
		        <>4__this16. = constant92
		          = entityManager15.
		        <>4__this16. = 
		        <>4__this16. = constant92
		          = entityManager15.
		        <>4__this16. = constant92
		          = entityManager15.
		        <>4__this16. = constant93
		          = entityManager15.
		        <>4__this16.m_StatePtr = constant92
		          = entityManager15.
		        <>4__this16._Query.__seqno = constant93
		          = entityManager15.
		        <>4__this16._EquipmentImpairedBuffs = constant92
		          = entityManager15.
		          = entityManager15.
		        <>4__this16.<>EquipItemFromInventoryJob_entityQuery = constant93
		        <>4__this16.<>EquipItemFromInventoryJob_profilerMarker = constant92
		        <>4__this16.<>TryGetEquippableData_LambdaJob0_entityQuery.__seqno = entityManager15
		    endif
            
		endif
        
		return

		INSN_181C31AB4:
		  = fromCharacter.

		System.String string = System.String.Format()

		INSN_181C31B25:
		  = fromCharacter.

		System.String string2 = System.String.Format()

		INSN_181C31B93:
		  = fromCharacter.

		System.String string3 = System.String.Format()

		UnityEngine.Debug.LogError(string3) //(Object message)

		INSN_181C31C0A:

		System.Int32 length = this.Length

		Unity.Entities.Entity item = this.Item

		[instruction error - managed method being called is null]

		if (item == 0)
            goto INSN_181C31C5C
        endif

		this.RemoveAt(length) //(Int32 index)

		INSN_181C31C5C:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipItemFromInventoryJob
	System.Void ReadFromDisplayClass(ProjectM.EquipItemFromInventorySystem/<>c__DisplayClass4_0& displayClass)
		this.handledEvents = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = displayClass.networkIdToEntityMap
		this.networkIdToEntityMap = networkIdToEntityMap
		ProjectM.EquipItemFromInventorySystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeArray`1<ProjectM.Buff> equipmentImpairBuffs = displayClass.equipmentImpairBuffs
		this.equipmentImpairBuffs = equipmentImpairBuffs
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipItemFromInventoryJob
	System.Void WriteToDisplayClass(ProjectM.EquipItemFromInventorySystem/<>c__DisplayClass4_0& displayClass)
		displayClass.handledEvents = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = this.networkIdToEntityMap
		displayClass.networkIdToEntityMap = networkIdToEntityMap
		ProjectM.EquipItemFromInventorySystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		Unity.Collections.NativeArray`1<ProjectM.Buff> equipmentImpairBuffs = this.equipmentImpairBuffs
		displayClass.equipmentImpairBuffs = equipmentImpairBuffs
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipItemFromInventoryJob
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.EquipItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipItemFromInventoryJob._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipItemFromInventoryJob
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.EquipItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipItemFromInventoryJob/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.EquipItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipItemFromInventoryJob/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		T t2 = .For()

		ProjectM.EquipItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipItemFromInventoryJob <>c__DisplayClass_EquipItemFromInventoryJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.EquipItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipItemFromInventoryJob>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_EquipItemFromInventoryJob.OriginalLambdaBody()

		.WriteBack(entity, local3, local3) //(Entity entity, T& lambdaComponent, T& originalComponent)

		.WriteBack()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipItemFromInventoryJob
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)

		if (constant1 == 0)
		endif
        
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.EquipItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipItemFromInventoryJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_equipItem._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.EquipItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipItemFromInventoryJob._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipItemFromInventoryJob
	System.Void ScheduleTimeInitialize(ProjectM.EquipItemFromInventorySystem componentSystem, ProjectM.EquipItemFromInventorySystem/<>c__DisplayClass4_0& displayClass)
		this.handledEvents = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = displayClass.networkIdToEntityMap
		this.networkIdToEntityMap = networkIdToEntityMap
		ProjectM.EquipItemFromInventorySystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeArray`1<ProjectM.Buff> equipmentImpairBuffs = displayClass.equipmentImpairBuffs
		this.equipmentImpairBuffs = equipmentImpairBuffs
		return


