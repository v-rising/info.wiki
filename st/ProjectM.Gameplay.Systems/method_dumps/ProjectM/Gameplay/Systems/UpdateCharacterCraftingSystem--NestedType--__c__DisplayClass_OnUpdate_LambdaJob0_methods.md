Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.UpdateCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Equipment& equipment, ProjectM.ControlledBy& controlledBy)
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.QueuedWorkstationCraftAction>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.QueuedWorkstationCraftActionItems>()

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager3 = .EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> buffer = .GetBuffer<ProjectM.QueuedWorkstationCraftAction>()

		        System.Int32 length = .Length

		        if (length > 0)

		            T item = .Item
		              = .
		            //UNKNOWN CLASS OFFSET READ HERE
		            //UNKNOWN CLASS OFFSET READ HERE

		            TValue item2 = .Item

		            Unity.Core.TimeData time = .Time

		            Unity.Entities.EntityManager entityManager4 = .EntityManager

		            Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer2 = .GetBuffer<ProjectM.RecipeOutputBuffer>()

		            System.Int32 length2 = .Length

		            System.Int32 length3 = .Length
		            System.Int32 1 = 1
		            System.Int32 2 = 2

		            ..ctor(length3, 2, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)

		            if (length2 > 0)

		                ProjectM.RecipeOutputBuffer item3 = .Item
		                local5 += 1
		                local5 += 1
		            endif
                    
		            ulong local29 = 0

		            Unity.Entities.EntityManager entityManager5 = .EntityManager
		            //UNKNOWN CLASS OFFSET READ HERE
		              = local29.

		            System.Boolean boolean3 = ProjectM.InventoryUtilities.HasFreeStackSpaceForItems()
		            //UNKNOWN CLASS OFFSET READ HERE
		              = entity.

		            System.Boolean boolean4 = .TryGetValue()

		            if (boolean4 == False)
                        goto INSN_18071CAEC
                    endif
		            ulong local34 = 0

		            Unity.Entities.EntityManager entityManager6 = .EntityManager

		            System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.EquippableData>()

		            if (boolean5 == False)
                        goto INSN_18071CAF3
                    endif
		            ulong local37 = 0

		            System.Boolean isEquipped = local5.IsEquipped(local34) //(EquipmentType equipmentType)

		            if (isEquipped != False)
                        goto INSN_18071CAF3
                    endif

		            System.Boolean isInventoryEquipped = ProjectM.EquipmentTypeExtensions.IsInventoryEquipped(local5) //(EquipmentType equipmentType)
		            System.Int64 local41 = 1

		            INSN_18071CAEC:

		            INSN_18071CAF3:

		            if (boolean3 != False)
                        goto INSN_18071CB83
                    endif

		            if (local41 == 0)
                        goto INSN_18071CB06
                    endif

		            INSN_18071CB06:
		            ulong local42 = 0

		            .set_Item(local42, local37) //(Int32 index, T value)
		        endif
                
		        return

		        INSN_18071CB83:

		        if (constant103 == 0)
                    goto INSN_18071CDA2
                endif
		        ulong local43 = 0

		        Unity.Entities.EntityManager entityManager7 = .EntityManager
		        //UNKNOWN CLASS OFFSET READ HERE
		          = local43.
		        //UNKNOWN CLASS OFFSET READ HERE

		        Unity.Entities.Entity entity = ProjectM.InventoryUtilitiesServer.CreateInventoryItemEntity()

		        Unity.Entities.EntityManager entityManager8 = .EntityManager

		        System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equippable>()

		        if (boolean6 == False)
                    goto INSN_18071CCDE
                endif

		        Unity.Entities.EntityManager entityManager9 = .EntityManager

		        System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.EquippableData>()

		        if (boolean7 == False)
                    goto INSN_18071CCDE
                endif
		        ulong local53 = 0

		        [instruction error - managed method being called is null]
		          = boolean7.

		        Unity.Entities.EntityManager entityManager10 = .EntityManager

		        .SetComponentData<ProjectM.Equippable>(entity, local53) //(Entity entity, T componentData)

		        .SetEquipped()

		        INSN_18071CCDE:

		        Unity.Entities.EntityManager entityManager11 = .EntityManager
		        System.Int64 local58 = 1
		        Unity.Entities.ComponentType[] local59 = new Unity.Entities.ComponentType[1]

		        Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ProgressAchievementEventV2>()
		        ulong local61 = 0
		        local59[0] = componentType

		        Unity.Entities.Entity entity2 = .CreateEntity(local59) //(ComponentType[] types)

		        Unity.Entities.EntityManager entityManager12 = .EntityManager

		        System.Boolean boolean8 = .AddComponentData<ProjectM.ProgressAchievementEventV2>(entity2, local61) //(Entity entity, T componentData)

		        INSN_18071CDA2:
		        ulong local67 = 0

		        Unity.Entities.EntityManager entityManager13 = .EntityManager
		        //UNKNOWN CLASS OFFSET READ HERE
		          = local67.
		        System.Int32 local70 = entity.Index

		        System.Boolean boolean9 = ProjectM.InventoryUtilitiesServer.TryAddOrEquipItem()
		        ProjectM.PrefabCollectionSystem prefabCollectionSystem = this.prefabCollectionSystem
		        System.Int32 local74 = entity.Index

		        Unity.Entities.Entity item4 = entityManager13.Item

		        Unity.Entities.EntityManager entityManager14 = .EntityManager
		        System.Int64 local78 = 1
		        Unity.Entities.ComponentType[] local79 = new Unity.Entities.ComponentType[1]

		        Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ProgressAchievementEventV2>()
		        ulong local81 = 0
		        local79[0] = componentType2

		        Unity.Entities.Entity entity3 = .CreateEntity(local79) //(ComponentType[] types)

		        Unity.Entities.EntityManager entityManager15 = .EntityManager

		        System.Boolean boolean10 = .AddComponentData<ProjectM.ProgressAchievementEventV2>(entity3, local81) //(Entity entity, T componentData)
		        entity3 += 1

		        Unity.Entities.EntityManager entityManager16 = .EntityManager

		        Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		          = componentData.

		        Unity.Entities.EntityManager entityManager17 = .EntityManager
		        ProjectM.PrefabCollectionSystem prefabCollectionSystem2 = this.prefabCollectionSystem

		        Unity.Entities.Entity scrollingCombatTextEventPrefab = prefabCollectionSystem2.ScrollingCombatTextEventPrefab
		          = .
		        ulong local97 = 0

		        Unity.Entities.Entity entity4 = ProjectM.ScrollingCombatTextMessage.Create()

		        Unity.Entities.EntityManager entityManager18 = .EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftActionItems> buffer3 = .GetBuffer<ProjectM.QueuedWorkstationCraftActionItems>()
		        local5 += entity3

		        System.Int32 length4 = .Length

		        if (local5 >= length4)
                    goto INSN_18071D181
                endif

		        T item5 = .Item

		        Unity.Entities.EntityManager entityManager19 = .EntityManager

		        System.Boolean boolean11 = .Exists()

		        if (boolean11 == False)
                    goto INSN_18071D132
                endif

		        Unity.Entities.EntityManager entityManager20 = .EntityManager

		        ProjectM.Shared.DestroyUtility.Destroy()

		        INSN_18071D132:

		        Unity.Entities.EntityManager entityManager21 = .EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftActionItems> buffer4 = .GetBuffer<ProjectM.QueuedWorkstationCraftActionItems>()

		        .RemoveAt(local5) //(Int32 index)

		        INSN_18071D181:

		        System.Int32 length5 = .Length

		        System.String string = System.String.Format("Index out of range when trying to remove/consume Crafting Requirements! Index: {0}, Buffer Length: {1}", local117, length5) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.LogError(string) //(Object message)

		        if (local5 >= entity3)
                    goto INSN_18071D0A0
                endif

		        Unity.Entities.EntityManager entityManager22 = .EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> buffer5 = .GetBuffer<ProjectM.QueuedWorkstationCraftAction>()

		        System.Int32 length6 = .Length

		        T item6 = .Item
		          = .
		        item6 -= item4

		        .set_Item(length6, length6) //(Int32 index, T value)

		        Unity.Entities.EntityManager entityManager23 = .EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> buffer6 = .GetBuffer<ProjectM.QueuedWorkstationCraftAction>()
		        ulong local131 = 0

		        .RemoveAt(local131) //(Int32 index)

		        Unity.Entities.EntityManager entityManager24 = .EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction> buffer7 = .GetBuffer<ProjectM.QueuedWorkstationCraftAction>()

		        System.Int32 length7 = .Length

		        if (length7 <= 0)
                    goto INSN_18071CB39
                endif

		        T item7 = .Item
		          = .
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.UpdateCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.UpdateCharacterCraftingSystem/<>c__DisplayClass3_0& displayClass)
		this.<>4__this = constant1
		ProjectM.PrefabCollectionSystem prefabCollectionSystem = displayClass.prefabCollectionSystem
		this.prefabCollectionSystem = prefabCollectionSystem
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		StunLocalization.LocalizationKey itemCraftedKey = displayClass.itemCraftedKey
		this.itemCraftedKey = itemCraftedKey
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.UpdateCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.UpdateCharacterCraftingSystem/<>c__DisplayClass3_0& displayClass)
		displayClass.<>4__this = constant1
		ProjectM.PrefabCollectionSystem prefabCollectionSystem = this.prefabCollectionSystem
		displayClass.prefabCollectionSystem = prefabCollectionSystem
		EntityCommandBufferSafe spawnCommandBuffer = this.spawnCommandBuffer
		displayClass.spawnCommandBuffer = spawnCommandBuffer
		StunLocalization.LocalizationKey itemCraftedKey = this.itemCraftedKey
		displayClass.itemCraftedKey = itemCraftedKey
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.UpdateCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.UpdateCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.UpdateCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.Gameplay.Systems.UpdateCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.UpdateCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		T t = .For()
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		ProjectM.ControlledBy controlledBy = .For()

		ProjectM.Gameplay.Systems.UpdateCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.UpdateCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()

		.WriteBack()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.UpdateCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 104 = 104
		ulong local4 = 0

		ProjectM.Gameplay.Systems.UpdateCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		System.Int32 _typeIndex = runtimes.runtime_equipment._typeIndex
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.Gameplay.Systems.UpdateCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.UpdateCharacterCraftingSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.UpdateCharacterCraftingSystem componentSystem, ProjectM.Gameplay.Systems.UpdateCharacterCraftingSystem/<>c__DisplayClass3_0& displayClass)
		this.<>4__this = constant1
		ProjectM.PrefabCollectionSystem prefabCollectionSystem = displayClass.prefabCollectionSystem
		this.prefabCollectionSystem = prefabCollectionSystem
		EntityCommandBufferSafe spawnCommandBuffer = displayClass.spawnCommandBuffer
		this.spawnCommandBuffer = spawnCommandBuffer
		StunLocalization.LocalizationKey itemCraftedKey = displayClass.itemCraftedKey
		this.itemCraftedKey = itemCraftedKey
		return


