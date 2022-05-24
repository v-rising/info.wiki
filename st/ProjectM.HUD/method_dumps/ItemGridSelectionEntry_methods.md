Type: ItemGridSelectionEntry


	Generated Pseudocode:

	Declaring Type: ItemGridSelectionEntry
	static System.Void RefreshData(ItemGridSelectionEntry entry, ItemGridSelectionEntry/Data data, ProjectM.ControllerType controllerType, ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> parent, System.Boolean showActionBarKey)
		System.Int32 local5 = controllerType.value__
		ulong local6 = 0
		ulong local7 = 0
		ulong local8 = 0

		if (local5 != 0)



	Generated Pseudocode:

	Declaring Type: ItemGridSelectionEntry
	static System.Void CreateInventorySlotDatas(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity inventoryOwner, ProjectM.GameDataSystem gameDataSystem, System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> output)
		ulong local4 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory()

		if (boolean != False)
		    ulong local7 = 0

		    System.Boolean boolean2 = .HasComponent<ProjectM.Restricted_InventoryBuffer>(inventoryOwner) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.Restricted_InventoryBuffer> buffer = .GetBuffer<ProjectM.Restricted_InventoryBuffer>(inventoryOwner) //(Entity entity)
		    endif
            
		    ulong local11 = 0

		    if ( <= local11)
                goto INSN_180CC9520
            endif
		    ulong local12 = 0

		    [instruction error - managed method being called is null]

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty != False)
                goto INSN_180CC9478
            endif

		    System.Int32 length = .Length

		    T item = .Item

		    INSN_180CC9478:

		    ItemGridSelectionEntry/Data data = ItemGridSelectionEntry.CreateInventorySlotData()
		      = data.

		    output.Add()
		    local11 += 1
		    local11 += 24

		    INSN_180CC9520:
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ItemGridSelectionEntry
	static System.Void CreateSpawnedUnitsSlotDatas(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity station, ProjectM.GameDataSystem gameDataSystem, System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> output)
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.SpawnedUnitsBuffer> buffer = .GetBuffer<ProjectM.SpawnedUnitsBuffer>(station) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<ProjectM.RefinementstationRecipesBuffer> buffer2 = .GetBuffer<ProjectM.RefinementstationRecipesBuffer>(station) //(Entity entity)

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = .

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		    System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()

		    if (boolean != False)

		        System.Int32 length2 = station.Length

		        if (length2 > 0)

		            ProjectM.RefinementstationRecipesBuffer item2 = station.Item
		            Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> RecipeHashLookupMap = gameDataSystem.<RecipeHashLookupMap>k__BackingField
		            ProjectM.PrefabGUID local17 = item2.RecipeGuid

		            System.Boolean boolean2 = .TryGetValue()

		            if (boolean2 != False)

		                Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer3 = .GetBuffer<ProjectM.RecipeOutputBuffer>()

		                Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputUnitBuffer> buffer4 = .GetBuffer<ProjectM.RecipeOutputUnitBuffer>()

		                System.Int32 length3 = .Length

		                if (length3 != 0)

		                    System.Int32 length4 = .Length

		                    if (length4 != 0)
		                        ulong local25 = 0

		                        ProjectM.RecipeOutputUnitBuffer item3 = .Item
		                        ProjectM.PrefabGUID local28 = item3.Guid
		                        System.Int32 local29 = station.Index

		                        [instruction error - managed method being called is null]

		                        if (item3 != 0)
                                    goto INSN_180CC99BE
                                endif
		                    endif
                            
		                    local5 += 1

		                    System.Int32 length5 = .Length

		                    INSN_180CC99BE:
		                    ulong local31 = 0

		                    ProjectM.RecipeOutputBuffer item4 = .Item

		                    Unity.Entities.Entity syncedEntityOrNull2 = .GetSyncedEntityOrNull()

		                    ItemGridSelectionEntry/Data data = ItemGridSelectionEntry.CreateSpawnedUnitSlotData()
		                      = data.

		                    output.Add()
		                endif
                        
		                local5 += 1

		                System.Int32 length6 = .Length
		            endif
                    
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ItemGridSelectionEntry
	static ItemGridSelectionEntry/Data CreateInventorySlotData(ProjectM.InventoryBuffer inventoryEntry, ProjectM.PrefabGUID restrictedType, ProjectM.GameDataSystem gameDataSystem, Unity.Entities.Entity inventoryOwner)
		ulong local5 = 0
		ulong local7 = 0
		System.Int32 112 = 112

		Unity.Entities.EntityManager entityManager = inventoryOwner.EntityManager
		ulong local11 = 0

		ProjectM.ManagedDataRegistry managedDataRegistry = inventoryOwner.ManagedDataRegistry

		System.Boolean boolean = .TryGet<ProjectM.ManagedItemData>()

		if (boolean != False)
		      = inventoryOwner.

		    System.Boolean boolean2 = .TryGetValue()

		    if (boolean2 != False)
		        ulong local15 = 0

		        System.Boolean boolean3 = restrictedType.TryGetSyncedEntity(local11) //(Entity& entity)

		        System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Durability>(entityManager, local11, local15) //(EntityManager entityManager, Entity entity, T& component)

		        if (boolean4 != False)
		            ulong local18 = 0
		        endif
                

		        System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.StoredBlood>(entityManager, local11, local5) //(EntityManager entityManager, Entity entity, T& component)

		        if (boolean5 == False)
                    goto INSN_180CC8FBF
                endif

		        ProjectM.ManagedDataRegistry managedDataRegistry2 = inventoryOwner.ManagedDataRegistry

		        System.Boolean boolean6 = .TryGet<ProjectM.UI.ManagedUnitBloodTypeData>(local5, local5) //(PrefabGUID prefabGUID, T& component)

		        if (boolean6 == False)
                    goto INSN_180CC8FBF
                endif
		          = local5.

		        ..ctor(local5) //(T value)

		        INSN_180CC8FBF:

		        System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equipment>()

		        if (boolean7 == False)
                    goto INSN_180CC9176
                endif
		        ulong local26 = 0

		        System.Boolean isEquipped = entityManager.IsEquipped(local5) //(Entity itemEntity)

		        if (isEquipped != False)
                    goto INSN_180CC9176
                endif

		        System.Boolean boolean8 = EntityManagerExtensions.TryGetComponentData<ProjectM.EquippableData>(entityManager, local5, local26) //(EntityManager entityManager, Entity entity, T& component)

		        if (boolean8 == False)
                    goto INSN_180CC9176
                endif

		        ProjectM.NetworkedEntity equipmentEntity = .GetEquipmentEntity(local5) //(EquipmentType equipmentType)

		        System.Boolean boolean9 = .TryGetSyncedEntity(local5) //(Entity& entity)

		        if (boolean9 == False)
                    goto INSN_180CC9176
                endif
		        ulong local34 = 0

		        System.Globalization.CultureData cultureData = System.Globalization.CultureData.GetCultureData(local34, local5) //(Int32 culture, Boolean bUseUserOverride)

		        [instruction error - managed method being called is null]

		        if (cultureData == 0)
                    goto INSN_180CC9176
                endif

		        System.Nullable`1<ProjectM.UI.ItemLevel> nullable = ProjectM.UI.GameplayHelper.TryGetItemLevel()
		          = nullable.

		        System.Nullable`1<ProjectM.UI.ItemLevel> nullable2 = ProjectM.UI.GameplayHelper.TryGetItemLevel()
		          = nullable2.

		        if ( == local5)
                    goto INSN_180CC9176
                endif

		        if (nullable2 == local5)
                    goto INSN_180CC9176
                endif

		        ProjectM.UI.ItemLevel value = .Value

		        ProjectM.UI.ItemLevel value2 = .Value

		        if (constant52 > )
                    goto INSN_180CC9170
                endif

		        ProjectM.UI.ItemLevel value3 = .Value

		        ProjectM.UI.ItemLevel value4 = .Value

		        if (constant57 <= )
                    goto INSN_180CC9176
                endif

		        INSN_180CC9170:

		        INSN_180CC9176:
		    else

		        ProjectM.ManagedDataRegistry managedDataRegistry3 = inventoryOwner.ManagedDataRegistry

		        ProjectM.ManagedItemData orDefault = .GetOrDefault<ProjectM.ManagedItemData>()
		        ulong local50 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (orDefault != 0)

		            if (orDefault != 0)
		            endif
                    
		        endif
                
		        inventoryEntry.ItemEntity = 
		        inventoryEntry.Stacks = constant18
		        inventoryEntry. = 
		        inventoryEntry. = constant18
		        inventoryEntry. = 
		        inventoryEntry. = constant18
		        inventoryEntry. = 
		        return inventoryEntry
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ItemGridSelectionEntry
	static ItemGridSelectionEntry/Data CreateSpawnedUnitSlotData(ProjectM.RecipeOutputBuffer outputItem, Unity.Entities.Entity syncedEntity, ProjectM.GameDataSystem gameDataSystem)
		System.Int32 112 = 112

		Unity.Entities.EntityManager entityManager = il2cppMethodInfo.EntityManager

		ProjectM.ManagedDataRegistry managedDataRegistry = il2cppMethodInfo.ManagedDataRegistry
		System.Int32 local8 = syncedEntity.Index

		System.Boolean boolean = il2cppMethodInfo.TryGet<ProjectM.ManagedItemData>()

		if (boolean == False)
		else
		      = local8.
		endif
        
		outputItem.Guid = 
		outputItem. = 
		outputItem. = 
		outputItem. = 
		outputItem. = 
		outputItem. = 
		outputItem. = 
		return outputItem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ItemGridSelectionEntry
	System.Void .ctor()

		base..ctor()
		return


