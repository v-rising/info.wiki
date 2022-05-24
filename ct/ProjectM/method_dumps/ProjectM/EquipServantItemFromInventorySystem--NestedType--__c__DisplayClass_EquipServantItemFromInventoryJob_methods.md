Type: <>c__DisplayClass_EquipServantItemFromInventoryJob


	Generated Pseudocode:

	Declaring Type: ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipServantItemFromInventoryJob
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.EquipServantItemFromInventoryEvent& equipItem, ProjectM.Network.FromCharacter& fromCharacter)
		ulong local5 = 0
		ulong local6 = 0
		System.Int32 96 = 96

		this.Add(local6) //(T& value)

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = .TryGetValue()

		    if (boolean2 != False)
		        ProjectM.EquipServantItemFromInventorySystem <>4__this = this.<>4__this
		        Unity.Entities.Entity character = fromCharacter.Character
		        ulong local13 = 0

		        Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		        System.Boolean isInteractingWithInventory = ProjectM.ClientEventValidation.IsInteractingWithInventory(character, local13, entityManager) //(Entity interactor, Entity inventory, EntityManager entityManager)
		        ProjectM.EquipServantItemFromInventorySystem <>4__this2 = this.<>4__this
		        Unity.Entities.Entity character2 = fromCharacter.Character
		        ulong local19 = 0

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        System.Boolean isInteractingWithInventory2 = ProjectM.ClientEventValidation.IsInteractingWithInventory(character2, local19, entityManager2) //(Entity interactor, Entity inventory, EntityManager entityManager)

		        if (isInteractingWithInventory != isInteractingWithInventory2)

		            if ( > local5)
		                Unity.Collections.NativeArray`1<ProjectM.Buff> equipmentImpairedBuffs = this.equipmentImpairedBuffs

		                [instruction error - managed method being called is null]

		                if (equipmentImpairedBuffs != 0)
                            goto INSN_181C32828
                        endif
		                local5 += 1
		                local5 += 24
		            endif
                    
		            ProjectM.EquipServantItemFromInventorySystem <>4__this3 = this.<>4__this

		            Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		            System.Boolean boolean3 = ProjectM.InventoryUtilities.TryGetInventory()

		            if (boolean3 == False)
                        goto INSN_181C32828
                    endif
		            System.Int32 slotIndex = equipItem.SlotIndex
		            ProjectM.EquipServantItemFromInventorySystem <>4__this4 = this.<>4__this

		            Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		            System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()

		            if (boolean4 == False)
                        goto INSN_181C32851
                    endif
		            ProjectM.EquipServantItemFromInventorySystem <>4__this5 = this.<>4__this

		            Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager

		            System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.EquippableData>()

		            if (boolean5 == False)
                        goto INSN_181C32828
                    endif
		            ProjectM.EquipServantItemFromInventorySystem <>4__this6 = this.<>4__this

		            Unity.Entities.EntityManager entityManager6 = <>4__this6.EntityManager

		            System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equippable>()

		            if (boolean6 == False)
                        goto INSN_181C32828
                    endif
		            ProjectM.EquipServantItemFromInventorySystem <>4__this7 = this.<>4__this

		            Unity.Entities.EntityManager entityManager7 = <>4__this7.EntityManager

		            System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantEquipment>()

		            if (boolean7 == False)
                        goto INSN_181C32828
                    endif

		            if (boolean7 == True)
                        goto INSN_181C32828
                    endif

		            System.Boolean boolean8 = boolean7.System.Collections.Generic.ICollection<System.Collections.Generic.KeyValuePair<TKey,TValue>>.get_IsReadOnly()

		            if (boolean8 != False)
                        goto INSN_181C324CF
                    endif
		            ProjectM.EquipServantItemFromInventorySystem <>4__this8 = this.<>4__this
		            ulong local51 = 0

		            Unity.Entities.EntityManager entityManager8 = <>4__this8.EntityManager

		            System.Boolean boolean9 = ProjectM.InventoryUtilitiesServer.TryRemoveItem()

		            if (boolean9 == False)
                        goto INSN_181C32828
                    endif

		            INSN_181C324CF:

		            ProjectM.PrefabGUID equipmentItemId = entityManager8.GetEquipmentItemId(local51) //(EquipmentType equipmentType)
		            ProjectM.EquipServantItemFromInventorySystem <>4__this9 = this.<>4__this
		            System.Int32 local59 = equipmentItemId.GuidHash

		            Unity.Entities.EntityManager entityManager9 = <>4__this9.EntityManager
		            ulong local62 = 0

		            System.Boolean boolean10 = ProjectM.InventoryUtilitiesServer.TryUnequipItem()
		            ulong local64 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (boolean10 == False)
                        goto INSN_181C32709
                    endif

		            ProjectM.NetworkedEntity equipmentEntity = .GetEquipmentEntity()
		            ProjectM.EquipServantItemFromInventorySystem <>4__this10 = this.<>4__this

		            Unity.Entities.World world = <>4__this10.World

		            ProjectM.GameDataSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.GameDataSystem>()
		            Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> ItemHashLookupMap = orCreateSystem.<ItemHashLookupMap>k__BackingField

		            if (boolean8 != False)
                        goto INSN_181C32651
                    endif
		            ProjectM.EquipServantItemFromInventorySystem <>4__this11 = this.<>4__this

		            Unity.Entities.EntityManager entityManager10 = <>4__this11.EntityManager
		            System.Int32 slotIndex2 = equipItem.SlotIndex

		            <>4__this11..ctor(slotIndex2) //(T value)

		            System.Boolean boolean11 = ProjectM.InventoryUtilitiesServer.TryAddItem()

		            INSN_181C32651:
		            ProjectM.EquipServantItemFromInventorySystem <>4__this12 = this.<>4__this

		            Unity.Entities.EntityManager entityManager11 = <>4__this12.EntityManager

		            System.Boolean boolean12 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equippable>()

		            if (boolean12 == False)
                        goto INSN_181C32709
                    endif
		            ulong local88 = 0

		            [instruction error - managed method being called is null]
		            boolean8 = boolean12

		            [instruction error - managed method being called is null]
		            ProjectM.EquipServantItemFromInventorySystem <>4__this13 = this.<>4__this
		              = boolean12.

		            Unity.Entities.EntityManager entityManager12 = <>4__this13.EntityManager

		            <>4__this13.SetComponentData<ProjectM.Equippable>()

		            INSN_181C32709:

		            [instruction error - managed method being called is null]
		            ProjectM.EquipServantItemFromInventorySystem <>4__this14 = this.<>4__this
		              = entityManager12.

		            Unity.Entities.EntityManager entityManager13 = <>4__this14.EntityManager

		            <>4__this14.SetComponentData<ProjectM.Equippable>()

		            <>4__this14.SetEquipped()
		            ProjectM.EquipServantItemFromInventorySystem <>4__this15 = this.<>4__this

		            Unity.Entities.EntityManager entityManager14 = <>4__this15.EntityManager

		            <>4__this15.SetComponentData<ProjectM.ServantEquipment>()
		        endif
                
		    endif
            
		    return

		    INSN_181C32851:
		      = fromCharacter.

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogError(string) //(Object message)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipServantItemFromInventoryJob
	System.Void ReadFromDisplayClass(ProjectM.EquipServantItemFromInventorySystem/<>c__DisplayClass4_0& displayClass)
		this.handledEvents = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = displayClass.networkIdToEntityMap
		this.networkIdToEntityMap = networkIdToEntityMap
		ProjectM.EquipServantItemFromInventorySystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeArray`1<ProjectM.Buff> equipmentImpairedBuffs = displayClass.equipmentImpairedBuffs
		this.equipmentImpairedBuffs = equipmentImpairedBuffs
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipServantItemFromInventoryJob
	System.Void WriteToDisplayClass(ProjectM.EquipServantItemFromInventorySystem/<>c__DisplayClass4_0& displayClass)
		displayClass.handledEvents = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = this.networkIdToEntityMap
		displayClass.networkIdToEntityMap = networkIdToEntityMap
		ProjectM.EquipServantItemFromInventorySystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		Unity.Collections.NativeArray`1<ProjectM.Buff> equipmentImpairedBuffs = this.equipmentImpairedBuffs
		displayClass.equipmentImpairedBuffs = equipmentImpairedBuffs
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipServantItemFromInventoryJob
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipServantItemFromInventoryJob._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipServantItemFromInventoryJob
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)
		ulong local3 = 0

		ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipServantItemFromInventoryJob/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipServantItemFromInventoryJob/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .

		T t2 = .For()

		ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipServantItemFromInventoryJob <>c__DisplayClass_EquipServantItemFromInventoryJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipServantItemFromInventoryJob>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_EquipServantItemFromInventoryJob.OriginalLambdaBody()

		.WriteBack()

		.WriteBack()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipServantItemFromInventoryJob
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipServantItemFromInventoryJob/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_equipItem._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipServantItemFromInventoryJob._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.EquipServantItemFromInventorySystem/ProjectM.<>c__DisplayClass_EquipServantItemFromInventoryJob
	System.Void ScheduleTimeInitialize(ProjectM.EquipServantItemFromInventorySystem componentSystem, ProjectM.EquipServantItemFromInventorySystem/<>c__DisplayClass4_0& displayClass)
		this.handledEvents = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.Network.NetworkId,Unity.Entities.Entity> networkIdToEntityMap = displayClass.networkIdToEntityMap
		this.networkIdToEntityMap = networkIdToEntityMap
		ProjectM.EquipServantItemFromInventorySystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		Unity.Collections.NativeArray`1<ProjectM.Buff> equipmentImpairedBuffs = displayClass.equipmentImpairedBuffs
		this.equipmentImpairedBuffs = equipmentImpairedBuffs
		return


