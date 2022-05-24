Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentTransferSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.EquipmentToEquipmentTransferEvent& transferItem, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local4 = 0
		System.Int32 96 = 96
		System.Int32 96 = 96
		ulong local10 = 0
		ulong local12 = 0

		this.Add(local10) //(T& value)
		ProjectM.EquipmentType equipmentType = transferItem.EquipmentType

		System.Boolean isValidEquipmentType = ProjectM.Equipment.IsValidEquipmentType(equipmentType) //(EquipmentType equipmentType)

		if (isValidEquipmentType != False)
		    ProjectM.EquipmentType equipmentType2 = transferItem.EquipmentType

		    System.Boolean boolean = ProjectM.ServantEquipment.CanEquip(equipmentType2) //(EquipmentType equipmentType)

		    if (boolean != False)

		        if ( > local4)
		            Unity.Collections.NativeArray`1<ProjectM.Buff> equipmentImpairedBuffs = this.equipmentImpairedBuffs

		            [instruction error - managed method being called is null]

		            if (equipmentImpairedBuffs != 0)
                        goto INSN_184681276
                    endif
		            local4 += 1
		            local4 += 24
		        endif
                

		        if (transferItem.EquipmentType == 2)
                    goto INSN_184681276
                endif

		        if (transferItem.ServantToCharacter != local4)
                    goto INSN_184681298
                endif

		        System.Boolean boolean2 = .TryGetValue()

		        if (boolean2 == False)
                    goto INSN_184681276
                endif
		        ProjectM.EquipmentTransferSystem <>4__this = this.<>4__this
		        Unity.Entities.Entity character = fromCharacter.Character
		        ulong local25 = 0

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		        System.Boolean isInteractingWithInventory = ProjectM.ClientEventValidation.IsInteractingWithInventory(character, local25, entityManager) //(Entity interactor, Entity inventory, EntityManager entityManager)

		        if (isInteractingWithInventory == False)
                    goto INSN_184681276
                endif
		        ProjectM.EquipmentTransferSystem <>4__this2 = this.<>4__this

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantEquipment>()

		        if (boolean3 == False)
                    goto INSN_184681276
                endif
		        ProjectM.EquipmentTransferSystem <>4__this3 = this.<>4__this

		        Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		        System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equipment>()

		        if (boolean4 == False)
                    goto INSN_184681276
                endif
		        ProjectM.EquipmentType equipmentType3 = transferItem.EquipmentType

		        ProjectM.PrefabGUID equipmentItemId = entityManager3.GetEquipmentItemId(equipmentType3) //(EquipmentType equipmentType)
		        ulong local40 = 0
		        System.Int32 local41 = equipmentItemId.GuidHash

		        [instruction error - managed method being called is null]
		        System.Int32 local43 = equipmentItemId.GuidHash

		        [instruction error - managed method being called is null]

		        if (equipmentItemId != 0)
                    goto INSN_184681276
                endif

		        ProjectM.NetworkedEntity equipmentEntity = .GetEquipmentEntity()
		        ProjectM.EquipmentType equipmentType4 = transferItem.EquipmentType
		        System.Int32 version = equipmentEntity._Entity.Version

		        ProjectM.PrefabGUID equipmentItemId2 = .GetEquipmentItemId(equipmentType4) //(EquipmentType equipmentType)
		        ulong local51 = 0
		        System.Int32 local52 = equipmentItemId2.GuidHash

		        [instruction error - managed method being called is null]
		        System.Int32 local54 = equipmentItemId2.GuidHash

		        [instruction error - managed method being called is null]

		        if (equipmentItemId2 != 0)
                    goto INSN_184681276
                endif
		        ProjectM.EquipmentTransferSystem <>4__this4 = this.<>4__this

		        Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		        System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equippable>()

		        if (boolean5 == False)
                    goto INSN_184681276
                endif
		        ProjectM.EquipmentTransferSystem <>4__this5 = this.<>4__this

		        Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager
		        ulong local62 = 0

		        System.Boolean boolean6 = ProjectM.InventoryUtilitiesServer.TryUnequipItem()

		        [instruction error - managed method being called is null]
		        ProjectM.EquipmentTransferSystem <>4__this6 = this.<>4__this
		          = boolean6.

		        Unity.Entities.EntityManager entityManager6 = <>4__this6.EntityManager

		        <>4__this6.SetComponentData<ProjectM.Equippable>()

		        <>4__this6.SetEquipped()
		        ProjectM.EquipmentTransferSystem <>4__this7 = this.<>4__this

		        Unity.Entities.EntityManager entityManager7 = <>4__this7.EntityManager

		        <>4__this7.SetComponentData<ProjectM.ServantEquipment>()

		        INSN_184681276:
		    endif
            
		    return

		    INSN_184681298:

		    System.Boolean boolean7 = equipmentType.TryGetValue()

		    if (boolean7 == False)
                goto INSN_184681276
            endif
		    ProjectM.EquipmentTransferSystem <>4__this8 = this.<>4__this
		    Unity.Entities.Entity character2 = fromCharacter.Character
		    ulong local75 = 0

		    Unity.Entities.EntityManager entityManager8 = <>4__this8.EntityManager

		    System.Boolean isInteractingWithInventory2 = ProjectM.ClientEventValidation.IsInteractingWithInventory(character2, local75, entityManager8) //(Entity interactor, Entity inventory, EntityManager entityManager)

		    if (isInteractingWithInventory2 == False)
                goto INSN_184681276
            endif
		    ProjectM.EquipmentTransferSystem <>4__this9 = this.<>4__this

		    Unity.Entities.EntityManager entityManager9 = <>4__this9.EntityManager

		    System.Boolean boolean8 = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantEquipment>()

		    if (boolean8 == False)
                goto INSN_184681276
            endif
		    ProjectM.EquipmentTransferSystem <>4__this10 = this.<>4__this

		    Unity.Entities.EntityManager entityManager10 = <>4__this10.EntityManager

		    System.Boolean boolean9 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equipment>()

		    if (boolean9 == False)
                goto INSN_184681276
            endif
		    ProjectM.EquipmentType equipmentType5 = transferItem.EquipmentType

		    ProjectM.PrefabGUID equipmentItemId3 = entityManager10.GetEquipmentItemId(equipmentType5) //(EquipmentType equipmentType)
		    ulong local90 = 0
		    System.Int32 local91 = equipmentItemId3.GuidHash

		    [instruction error - managed method being called is null]
		    System.Int32 local93 = equipmentItemId3.GuidHash

		    [instruction error - managed method being called is null]

		    if (equipmentItemId3 != 0)
                goto INSN_184681276
            endif

		    ProjectM.NetworkedEntity equipmentEntity2 = .GetEquipmentEntity()
		    ProjectM.EquipmentType equipmentType6 = transferItem.EquipmentType
		    System.Int32 version2 = equipmentEntity2._Entity.Version

		    ProjectM.PrefabGUID equipmentItemId4 = .GetEquipmentItemId(equipmentType6) //(EquipmentType equipmentType)
		    ulong local101 = 0
		    System.Int32 local102 = equipmentItemId4.GuidHash

		    [instruction error - managed method being called is null]
		    System.Int32 local104 = equipmentItemId4.GuidHash

		    [instruction error - managed method being called is null]

		    if (equipmentItemId4 != 0)
                goto INSN_184681276
            endif
		    ProjectM.EquipmentTransferSystem <>4__this11 = this.<>4__this

		    Unity.Entities.EntityManager entityManager11 = <>4__this11.EntityManager

		    System.Boolean boolean10 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equippable>()

		    if (boolean10 == False)
                goto INSN_184681276
            endif
		    ProjectM.EquipmentTransferSystem <>4__this12 = this.<>4__this

		    Unity.Entities.EntityManager entityManager12 = <>4__this12.EntityManager
		    ulong local112 = 0

		    System.Boolean boolean11 = ProjectM.InventoryUtilitiesServer.TryUnequipServantItem()

		    [instruction error - managed method being called is null]
		    ProjectM.EquipmentTransferSystem <>4__this13 = this.<>4__this
		      = boolean11.

		    Unity.Entities.EntityManager entityManager13 = <>4__this13.EntityManager

		    <>4__this13.SetComponentData<ProjectM.Equippable>()

		    <>4__this13.SetEquipped()
		    ProjectM.EquipmentTransferSystem <>4__this14 = this.<>4__this

		    Unity.Entities.EntityManager entityManager14 = <>4__this14.EntityManager
		      = entityManager14.
		    <>4__this14. = constant83
		      = entityManager14.
		    <>4__this14. = 
		      = entityManager14.
		    <>4__this14. = constant83
		      = entityManager14.
		    <>4__this14. = 
		      = entityManager14.
		    <>4__this14. = constant83
		      = entityManager14.
		    <>4__this14. = 
		    <>4__this14. = constant83
		      = entityManager14.
		    <>4__this14. = constant83
		      = entityManager14.
		    <>4__this14. = constant84
		      = entityManager14.
		    <>4__this14.m_StatePtr = constant83
		      = entityManager14.
		    <>4__this14._Query.__seqno = constant84
		      = entityManager14.
		    <>4__this14._EquipmentImpairedBuffs = constant83
		      = entityManager14.
		      = entityManager14.
		    <>4__this14.<>OnUpdate_LambdaJob0_entityQuery = constant84
		    <>4__this14.<>OnUpdate_LambdaJob0_profilerMarker = constant83
		    <>4__this14. = entityManager14

		    <>4__this14.SetComponentData<ProjectM.Equipment>()
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentTransferSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.EquipmentTransferSystem/<>c__DisplayClass4_0& displayClass)
		this.handledEvents = constant1
		Unity.Collections.NativeArray`1<ProjectM.Buff> equipmentImpairedBuffs = displayClass.equipmentImpairedBuffs
		this.equipmentImpairedBuffs = equipmentImpairedBuffs
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = displayClass.networkIdToEntityMap
		this.networkIdToEntityMap = networkIdToEntityMap
		ProjectM.EquipmentTransferSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentTransferSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.EquipmentTransferSystem/<>c__DisplayClass4_0& displayClass)
		displayClass.handledEvents = constant1
		Unity.Collections.NativeArray`1<ProjectM.Buff> equipmentImpairedBuffs = this.equipmentImpairedBuffs
		displayClass.equipmentImpairedBuffs = equipmentImpairedBuffs
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = this.networkIdToEntityMap
		displayClass.networkIdToEntityMap = networkIdToEntityMap
		ProjectM.EquipmentTransferSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentTransferSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.EquipmentTransferSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentTransferSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.EquipmentTransferSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.EquipmentTransferSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()

		T t2 = .For()

		ProjectM.EquipmentTransferSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.EquipmentTransferSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentTransferSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.EquipmentTransferSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_transferItem._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.EquipmentTransferSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipmentTransferSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.EquipmentTransferSystem componentSystem, ProjectM.EquipmentTransferSystem/<>c__DisplayClass4_0& displayClass)
		this.handledEvents = constant1
		Unity.Collections.NativeArray`1<ProjectM.Buff> equipmentImpairedBuffs = displayClass.equipmentImpairedBuffs
		this.equipmentImpairedBuffs = equipmentImpairedBuffs
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = displayClass.networkIdToEntityMap
		this.networkIdToEntityMap = networkIdToEntityMap
		ProjectM.EquipmentTransferSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this


