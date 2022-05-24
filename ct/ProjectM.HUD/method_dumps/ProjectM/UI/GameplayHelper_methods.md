Type: GameplayHelper


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static System.Void GetSalvageInfo(Unity.Entities.EntityManager entityManager, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabCollectionSystem prefabCollectionSystem, ItemGridSelectionEntry item, System.Collections.Generic.List`1<CostData>& salvageList, System.Boolean& isSalvageable, System.Boolean& hasDurability)
		ulong local7 = 0
		ulong local8 = 0
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = prefabCollectionSystem._PrefabGuidToEntityMap
		ProjectM.PrefabGUID entryId = item.EntryId

		Unity.Entities.Entity item = .Item
		Unity.Entities.Entity syncedEntity = item.SyncedEntity
		ulong local13 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (item != 0)

		    System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Salvageable>()

		    if (boolean != False)
                goto INSN_182B8A8CA
            endif
		endif
        

		System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Salvageable>()

		if (boolean2 != False)
            goto INSN_182B8A8CA
        endif

		INSN_182B8A8CA:
		ulong local18 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean2 != False)
            goto INSN_182B8A99F
        endif
		Unity.Entities.Entity syncedEntity2 = item.SyncedEntity
		ulong local21 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean2 == False)
            goto INSN_182B8A944
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.RecipeRequirementBuffer> buffer = syncedEntity2.GetBuffer<ProjectM.RecipeRequirementBuffer>()

		System.Int32 length = .Length

		INSN_182B8A944:
		ulong local27 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (length != 0)
            goto INSN_182B8A962
        endif

		INSN_182B8A962:

		Unity.Entities.DynamicBuffer`1<ProjectM.RecipeRequirementBuffer> buffer2 = local8.GetBuffer<ProjectM.RecipeRequirementBuffer>()

		System.Int32 length2 = .Length
		System.Boolean local32 = length2 > 0

		INSN_182B8A99F:
		syncedEntity2.Index = 1
		Unity.Entities.Entity syncedEntity3 = item.SyncedEntity

		System.Boolean boolean3 = .HasComponent<ProjectM.Shared.Durability>(syncedEntity3) //(Entity entity)

		.Clear()

		if (constant43 == local8)
            goto INSN_182B8AC90
        endif
		Unity.Entities.Entity syncedEntity4 = item.SyncedEntity
		ulong local36 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean3 != False)
            goto INSN_182B8AA20
        endif

		INSN_182B8AA20:

		Unity.Entities.DynamicBuffer`1<ProjectM.RecipeRequirementBuffer> buffer3 = syncedEntity4.GetBuffer<ProjectM.RecipeRequirementBuffer>()

		System.Int32 length3 = syncedEntity4.Length
		ulong local41 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (length3 == 0)
            goto INSN_182B8AC90
        endif
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap2 = prefabCollectionSystem._PrefabGuidToEntityMap

		Unity.Entities.Entity item2 = .Item
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)

		Unity.Entities.DynamicBuffer`1<ProjectM.RecipeRequirementBuffer> buffer4 = .GetBuffer<ProjectM.RecipeRequirementBuffer>()

		System.Int32 length4 = .Length

		if (length4 <= 0)
            goto INSN_182B8AC90
        endif

		ProjectM.RecipeRequirementBuffer item3 = .Item

		ProjectM.ManagedDataRegistry managedDataRegistry = gameDataSystem.ManagedDataRegistry
		ProjectM.PrefabGUID local51 = item3.Guid

		System.Boolean boolean4 = gameDataSystem.TryGet<ProjectM.ManagedItemData>(local51, local8) //(PrefabGUID prefabGUID, T& component)

		if (boolean4 == False)
            goto INSN_182B8AC74
        endif
		Unity.Entities.Entity syncedEntity5 = item.SyncedEntity
		ulong local54 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean4 == False)
            goto INSN_182B8ABC0
        endif

		System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Durability>()

		if (boolean5 == False)
            goto INSN_182B8ABC0
        endif

		System.Single single = UnityEngine.Mathf.Max()

		INSN_182B8ABC0:
		  = single * .

		System.Int32 int32 = UnityEngine.Mathf.FloorToInt(single) //(Single f)

		if (int32 <= 0)
            goto INSN_182B8AC74
        endif
		ulong local62 = 0
		  = local8.
		  = local8.

		syncedEntity5.Add(local8) //(T item)

		INSN_182B8AC74:
		local8 += 1

		System.Int32 length5 = syncedEntity5.Length

		INSN_182B8AC90:
		return

		Unity.Entities.DynamicBuffer`1<ProjectM.RecipeRequirementBuffer> buffer5 = syncedEntity5.GetBuffer<ProjectM.RecipeRequirementBuffer>()

		System.Int32 length6 = syncedEntity5.Length

		if (length6 <= 0)
            goto INSN_182B8AC90
        endif

		ProjectM.RecipeRequirementBuffer item4 = syncedEntity5.Item

		ProjectM.ManagedDataRegistry managedDataRegistry2 = gameDataSystem.ManagedDataRegistry
		ProjectM.PrefabGUID local70 = item4.Guid

		System.Boolean boolean6 = gameDataSystem.TryGet<ProjectM.ManagedItemData>(local70, local8) //(PrefabGUID prefabGUID, T& component)

		if (boolean6 == False)
            goto INSN_182B8AE76
        endif
		Unity.Entities.Entity syncedEntity6 = item.SyncedEntity
		ulong local73 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean6 == False)
            goto INSN_182B8ADD0
        endif

		System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Durability>()

		if (boolean7 == False)
            goto INSN_182B8ADD0
        endif

		System.Single single2 = UnityEngine.Mathf.Max(0.10000000149011612, local8) //(Single a, Single b)

		INSN_182B8ADD0:

		System.Int32 int322 = UnityEngine.Mathf.FloorToInt(single2) //(Single f)

		if (int322 <= 0)
            goto INSN_182B8AE76
        endif
		ulong local81 = 0
		  = local8.
		  = local8.

		syncedEntity6.Add(local8) //(T item)

		INSN_182B8AE76:
		local8 += 1

		System.Int32 length7 = syncedEntity6.Length
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static System.Collections.Generic.List`1<CostData> TryGetRequirements(System.Nullable`1<Unity.Entities.Entity> localPlayer, System.Nullable`1<Unity.Entities.Entity> localUser, Unity.Entities.EntityManager entityManager, ProjectM.GameDataSystem gameDataSystem, System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,System.Collections.Generic.List`1<CostData>> cachedRecipeRequirements, ProjectM.PrefabCollectionSystem prefabCollectionSystem, ProjectM.PrefabGUID entry, Unity.Entities.Entity entryPrefab)
		ulong local8 = 0
		ulong local9 = 0

		if ( != local8)

		    System.Boolean boolean = .HasComponent<ProjectM.BlueprintRequirementBuffer>()

		    if (boolean == False)

		        System.Boolean boolean2 = .HasComponent<ProjectM.RequiredProgressionToConsume>()

		        if (boolean2 == False)
                    goto INSN_182B8EA43
                endif
		    endif
            

		    System.Boolean boolean3 = .TryGetValue(localUser, local9) //(TKey key, TValue& value)

		    if (boolean3 != False)
                goto INSN_182B8E5EB
            endif
		    System.Collections.Generic.List`1<CostData> list = new System.Collections.Generic.List`1<CostData>()

		    list..ctor()
		    throw new System.NullReferenceException()
		    ulong local15 = 0

		    INSN_182B8E5EB:

		    list.Clear()

		    System.Boolean boolean4 = list.HasComponent<ProjectM.BlueprintRequirementBuffer>()

		    if (boolean4 == False)
                goto INSN_182B8E7BA
            endif

		    Unity.Entities.Entity value = localPlayer.Value

		    System.Boolean boolean5 = ProjectM.InventoryUtilities.TryGetInventory()

		    if (boolean5 == False)
                goto INSN_182B8E7BA
            endif

		    Unity.Entities.DynamicBuffer`1<ProjectM.BlueprintRequirementBuffer> buffer = .GetBuffer<ProjectM.BlueprintRequirementBuffer>(value) //(Entity entity)

		    System.Int32 length = .Length

		    if (length <= 0)
                goto INSN_182B8EA16
            endif
		    ulong local22 = 0

		    ProjectM.BlueprintRequirementBuffer item = .Item
		    ProjectM.PrefabGUID local25 = item.PrefabGUID
		    ProjectM.PrefabGUID local26 = item.PrefabGUID

		    System.Boolean boolean6 = ProjectM.InventoryUtilities.HasItemInInventory()

		    ProjectM.ManagedDataRegistry managedDataRegistry = gameDataSystem.ManagedDataRegistry
		    ProjectM.PrefabGUID local30 = item.PrefabGUID

		    System.Boolean boolean7 = .TryGet<ProjectM.ManagedItemData>()

		    if (boolean7 == False)
                goto INSN_182B8E79B
            endif
		    ulong local32 = 0
		      = local30.
		      = local30.

		    list.Add()

		    INSN_182B8E79B:
		    local15 += 1

		    System.Int32 length2 = list.Length

		    INSN_182B8E7BA:

		    System.Boolean boolean8 = list.HasComponent<ProjectM.RequiredProgressionToConsume>(local15) //(Entity entity)

		    if (boolean8 == False)
                goto INSN_182B8EA16
            endif
		    ulong local36 = 0

		    [instruction error - managed method being called is null]

		    if ( == 0)
                goto INSN_182B8E85A
            endif

		    Unity.Entities.Entity value2 = local22.Value

		    System.Boolean boolean9 = local22.HasComponent<ProjectM.ProgressionMapper>(value2) //(Entity entity)

		    if (boolean9 == False)
                goto INSN_182B8E85A
            endif

		    Unity.Entities.Entity value3 = local22.Value

		    ProjectM.ProgressionMapper componentData = .GetComponentData<ProjectM.ProgressionMapper>()
		      = componentData.

		    System.Boolean boolean10 = .TryGetSyncedEntity()

		    INSN_182B8E85A:

		    Unity.Entities.DynamicBuffer`1<ProjectM.RequiredProgressionToConsume> buffer2 = .GetBuffer<ProjectM.RequiredProgressionToConsume>()
		    ulong local44 = 0

		    System.Int32 length3 = .Length

		    if (length3 <= 0)
                goto INSN_182B8EA16
            endif

		    ProjectM.RequiredProgressionToConsume item2 = .Item
		    ProjectM.PrefabGUID local47 = item2.RequirementGuid
		    System.Int32 local48 = local47.GuidHash

		    System.Boolean boolean11 = ProjectM.ProgressionUtility.HasUnlockedProgression()

		    ProjectM.ManagedDataRegistry managedDataRegistry2 = gameDataSystem.ManagedDataRegistry
		    System.Int32 local52 = local47.GuidHash

		    System.Boolean boolean12 = .TryGet<ProjectM.ManagedTechData>()

		    if (boolean12 == False)
                goto INSN_182B8E9FA
            endif
		      = local22.

		    ProjectM.AssetGuid assetGuid = ProjectM.UI.GameplayHelper.TryGetItemName()
		    ulong local56 = 0
		    System.Boolean local57 = boolean11 != False

		    if ( == local44)
                goto INSN_182B8E9A8
            endif
		      = gameDataSystem.

		    INSN_182B8E9A8:
		      = gameDataSystem.

		    list.Add()

		    INSN_182B8E9FA:
		    local44 += 1

		    System.Int32 length4 = list.Length

		    INSN_182B8EA16:
		    return list
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static System.Nullable`1<ProjectM.UI.RepairCost> TryGetRepairCost(System.Nullable`1<Unity.Entities.Entity> localPlayer, System.Nullable`1<ProjectM.UI.DurabilityInfo> durabilityInfo, System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,System.Collections.Generic.List`1<CostData>> cachedRepairCosts, Unity.Entities.EntityManager entityManager, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabGUID entry, ProjectM.PrefabCollectionSystem prefabCollectionSystem, System.Nullable`1<Unity.Entities.Entity> entity, System.Nullable`1<ProjectM.RecipeData> recipeData, System.Nullable`1<Unity.Entities.Entity> container)
		ulong local10 = 0
		ulong local11 = 0

		if ( != local10)

		    if ( != local10)

		        T value = .Value
		          = .

		        if (value != local11)

		            if ( != local11)

		                Unity.Entities.Entity value2 = .Value

		                System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Durability>()

		                if (boolean != False)

		                    Unity.Entities.Entity value3 = durabilityInfo.Value

		                    System.Boolean boolean2 = ProjectM.InventoryUtilities.TryGetInventory()

		                    if (boolean2 != False)

		                        System.Boolean boolean3 = entityManager.TryGetValue(cachedRepairCosts, local11) //(TKey key, TValue& value)

		                        if (boolean3 == False)
		                            System.Collections.Generic.List`1<CostData> list = new System.Collections.Generic.List`1<CostData>()

		                            list..ctor()
		                            throw new System.NullReferenceException()
		                        endif
                                

		                        local11.Clear()
		                          = boolean3.

		                        System.Boolean boolean4 = local11.TryGetValue()

		                        System.Int32 length = .Length

		                        if (length <= 0)
                                    goto INSN_182B8E317
                                endif

		                        ProjectM.ItemRepairBuffer item = .Item

		                        ProjectM.ManagedDataRegistry managedDataRegistry = local11.ManagedDataRegistry
		                        ProjectM.PrefabGUID local27 = item.Guid

		                        System.Boolean boolean5 = local11.TryGet<ProjectM.ManagedItemData>()

		                        if (boolean5 == False)
                                    goto INSN_182B8E2FA
                                endif

		                        if (item == 0)
                                    goto INSN_182B8E2FA
                                endif

		                        if (boolean5.FalseString != 0)
                                    goto INSN_182B8E213
                                endif
		                        ProjectM.PrefabGUID local29 = item.Guid
		                        ProjectM.PrefabGUID local30 = item.Guid

		                        System.Boolean boolean6 = ProjectM.InventoryUtilities.HasItemInInventory()
		                        ulong local33 = 0
		                          = local30.
		                          = local30.

		                        INSN_182B8E213:

		                        Unity.Entities.Entity value4 = .Value

		                        Unity.Entities.Entity value5 = .Value

		                        System.Boolean boolean7 = ProjectM.InventoryUtilities.HasItemInInventory2()
		                        boolean6 = boolean7
		                        ulong local40 = 0
		                          = value4.
		                          = value4.

		                        local11.Add(value4) //(T item)

		                        INSN_182B8E2FA:
		                        local11 += 1

		                        System.Int32 length2 = .Length

		                        INSN_182B8E317:

		                        .Dispose()
		                        ulong local43 = 0

		                        if ( == local43)
                                    goto INSN_182B8E359
                                endif

		                        ..ctor(local11) //(T value)
		                    else
		                        ulong local44 = 0

		                        INSN_182B8E359:
		                    endif
                            
		                    localPlayer.value = local44
		                    return localPlayer
		                    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static System.Boolean RelicAlreadyExist(Unity.Entities.EntityManager entityManager, ProjectM.Shared.RelicType relicType)
		System.Int32 2 = 2

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> allEntities = .GetAllEntities()
		ulong local5 = 0
		ulong local6 = 0

		if (allEntities > 0)

		    System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Relic>()

		    if (boolean != False)

		        if ( != relicType)
		        endif
                
		        local6 += 1
		        local6 += 8
		    else
		    endif
            
		endif
        
		throw new System.MissingMethodException()
		return local5



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static System.Boolean AffordToRepair(Unity.Entities.Entity entity, Unity.Entities.Entity localPlayer, Unity.Entities.EntityManager entityManager, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabCollectionSystem prefabCollectionSystem, Unity.Entities.Entity additionalContainer)
		ulong local7 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory()

		if (boolean != False)

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Durability>()

		    if (boolean2 != False)
		          = boolean2.

		        Unity.Collections.NativeList`1<ProjectM.ItemRepairBuffer> repairCost = entityManager.GetRepairCost()

		        System.Int32 length = entityManager.Length

		        if (length > 0)

		            System.Int32 length2 = entityManager.Length

		            if (length2 > 0)

		                ProjectM.ItemRepairBuffer item = entityManager.Item
		                ulong local15 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (item == 0)
		                    ProjectM.PrefabGUID local17 = item.Guid
		                    ProjectM.PrefabGUID local18 = item.Guid

		                    System.Boolean boolean3 = ProjectM.InventoryUtilities.HasItemInInventory()
		                else
		                    ProjectM.PrefabGUID local20 = item.Guid

		                    System.Boolean boolean4 = ProjectM.InventoryUtilities.HasItemInInventory2()
		                endif
                        

		                if (boolean4 == False)
                            goto INSN_182B8A1F7
                        endif
		                local7 += 1

		                System.Int32 length3 = entityManager.Length
		            endif
                    
		        else
		            ulong local23 = 0
		        endif
                
		        return local23
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static System.Nullable`1<ProjectM.UI.DurabilityInfo> TryGetDurability(Unity.Entities.EntityManager entityManager, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabCollectionSystem prefabCollectionSystem, ProjectM.PrefabGUID entry, System.Nullable`1<Unity.Entities.Entity> entity)
		ulong local5 = 0

		Unity.Entities.Entity value = .Value

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Durability>()

		if (boolean != False)
		    ulong local8 = 0

		    gameDataSystem..ctor(value) //(T value)
		else
		    ulong local10 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean != False)
		          = entry.

		        Unity.Entities.Entity item = local10.Item

		        System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Durability>()

		        if (boolean2 != False)
		        endif
                
		    endif
            
		    entityManager.m_EntityDataAccess = 
		    return entityManager
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static System.Void TryGetCastleFloorName(ProjectM.StationBonusRequirement requirement, ProjectM.UI.CastleFloorsLocalizationKeys castleFloorsLocalizationKeys, ProjectM.CastleBuilding.CastleFloorTypes matchingFloorType, System.Nullable`1<StunLocalization.LocalizationKey>& floorType)
		System.Int32 local4 = matchingFloorType.value__
		System.Int32 local5 = requirement.value__

		if (constant1 == 0)
		endif
        

		if (local5 != 1)
            goto INSN_182B8BF0D
        endif
		System.Int32 local6 = local4 - 1

		if (local6 > 11)
            goto INSN_182B8BF0D
        endif
		requirement += constant6
		StunLocalization.LocalizationKey hallway = castleFloorsLocalizationKeys.Hallway

		requirement..ctor()
		floorType.value = hallway

		INSN_182B8BF0D:
		ulong local20 = 0
		floorType.value = local20
		floorType. = local20
		floorType. = local20
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static System.String TryGetBlueprintTypeName(ProjectM.BlueprintType type, ProjectM.UI.BlueprintTypeLocalizationKeys blueprintTypeLocalizationKeys)

		if (type <= 16)
		    System.Int32 local2 = type.value__
		    type += constant2
		    System.Int64 local5 = 1

		    System.String string = StunLocalization.Localization.Get()
		    return string
		      = local5.
		      = local5.
		      = local5.
		      = local5.
		      = local5.
		      = local5.
		      = local5.
		      = local5.
		      = local5.
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static System.Nullable`1<ProjectM.UI.BloodPotionInfo> TryGetBloodPotionInfo(Unity.Entities.EntityManager entityManager, System.Nullable`1<Unity.Entities.Entity> item, ProjectM.GameDataSystem gameDataSystem)
		ulong local3 = 0

		if ( != local3)

		    Unity.Entities.Entity value = gameDataSystem.Value

		    System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.StoredBlood>()

		    if (boolean != False)
                goto INSN_182B8BB28
            endif
		endif
        
		entityManager.m_EntityDataAccess = 
		entityManager. = 
		return entityManager

		INSN_182B8BB28:
		ulong local8 = 0

		ProjectM.ManagedDataRegistry managedDataRegistry = il2cppMethodInfo.ManagedDataRegistry

		System.Boolean boolean2 = il2cppMethodInfo.TryGet<ProjectM.UI.ManagedUnitBloodTypeData>()

		if (boolean2 == False)
            goto INSN_182B8BB94
        endif
		  = boolean2.

		INSN_182B8BB94:

		il2cppMethodInfo..ctor(local8) //(T value)
		entityManager.m_EntityDataAccess = 
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static System.Nullable`1<ProjectM.UI.BloodBuffInfo> TryGetBloodBuffInfo(Unity.Entities.EntityManager entityManager, System.Nullable`1<Unity.Entities.Entity> localPlayer, ProjectM.PrefabCollectionSystem prefabCollectionSystem, ProjectM.GameDataSystem gameDataSystem)
		ulong local4 = 0
		ulong local5 = 0

		if ( != local4)

		    Unity.Entities.Entity value = prefabCollectionSystem.Value

		    System.Boolean boolean = prefabCollectionSystem.HasComponent<ProjectM.Blood>(value) //(Entity entity)

		    if (boolean != False)

		        Unity.Entities.Entity value2 = prefabCollectionSystem.Value

		        ProjectM.Blood componentData = prefabCollectionSystem.GetComponentData<ProjectM.Blood>()
		        System.Single quality = componentData.Quality
		        System.Collections.Generic.List`1<System.Collections.Generic.KeyValuePair`2<ProjectM.DescriptionWrapper,System.Single>> list = new System.Collections.Generic.List`1<System.Collections.Generic.KeyValuePair`2<ProjectM.DescriptionWrapper,System.Single>>()

		        list..ctor()

		        ProjectM.ManagedDataRegistry managedDataRegistry = .ManagedDataRegistry

		        System.Boolean boolean2 = .TryGet<ProjectM.UI.ManagedUnitBloodTypeData>()

		        if (boolean2 != False)
		            T[] _items = list._items
		            System.Object _syncRoot = list._syncRoot
		              = gameDataSystem.

		            Unity.Entities.Entity item = .Item

		            Unity.Entities.DynamicBuffer`1<ProjectM.UI.UnitBloodTypeBuffs> buffer = .GetBuffer<ProjectM.UI.UnitBloodTypeBuffs>()

		            System.Int32 length = .Length

		            if (length > 0)

		                ProjectM.UI.UnitBloodTypeBuffs item2 = .Item

		                ProjectM.ManagedDataRegistry managedDataRegistry2 = .ManagedDataRegistry
		                System.Single local30 = item2.MinQuality

		                System.Boolean boolean3 = .TryGet<ProjectM.ManagedDescriptionData>()

		                if (boolean3 != False)
		                      = gameDataSystem.
		                    System.Single local32 = item2.MinQuality

		                    System.Boolean boolean4 = .TryGetValue(local32, local5) //(TKey key, TValue& item)

		                    if (boolean4 != False)
		                          = local5.

		                        ..ctor(local32, local5) //(TKey key, TValue value)

		                        list.Add()
		                    endif
                            
		                    local5 += 1

		                    System.Int32 length2 = .Length
		                endif
                        

		                ..ctor(list) //(T value)
		                entityManager.m_EntityDataAccess = local16
		                entityManager. = local4
		                entityManager. = local16
		                return entityManager
		            endif
                    
		            ulong local37 = 0
		            entityManager.m_EntityDataAccess = local37
		            entityManager. = local37
		            entityManager. = local37
		            return entityManager
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static System.Nullable`1<StunLocalization.LocalizationKey> TryGetAsVBloodFromItemName(Unity.Entities.EntityManager entityManager, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabCollectionSystem prefabCollectionSystem, ProjectM.PrefabGUID prefabGUID)
		ulong local5 = 0
		  = prefabGUID.

		Unity.Entities.Entity item = .Item

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.VBloodItemSource>()

		if (boolean != False)
		      = prefabGUID.

		    Unity.Entities.Entity item2 = gameDataSystem.Item

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.CharacterHUD>()

		    if (boolean2 != False)
		        ulong local10 = 0

		        ..ctor(item2) //(T value)
		        entityManager.m_EntityDataAccess = local10
		        entityManager. = local10
		        return entityManager
		    endif
            
		    ulong local11 = 0
		    entityManager.m_EntityDataAccess = local11
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static System.Boolean TryGetConsumableTooltip(Unity.Entities.EntityManager entityManager, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabCollectionSystem prefabCollectionSystem, ProjectM.PrefabGUID prefabGUID, System.String& consumableDesc)
		System.Int32 local5 = prefabGUID.GuidHash
		ulong local6 = 0
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = prefabCollectionSystem._PrefabGuidToEntityMap

		Unity.Entities.Entity item = .Item

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.CastAbilityOnConsume>()

		if (boolean != False)
		    Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap2 = prefabCollectionSystem._PrefabGuidToEntityMap

		    Unity.Entities.Entity item2 = .Item

		    System.Boolean boolean2 = .HasComponent<ProjectM.AbilityTooltipData>(item2) //(Entity entity)

		    if (boolean2 != False)

		        ProjectM.AbilityTooltipData componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.AbilityTooltipData>()
		        Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap3 = prefabCollectionSystem._PrefabGuidToEntityMap
		        ProjectM.PrefabGUID spawnPrefabOnCast = componentData.SpawnPrefabOnCast

		        System.Boolean boolean3 = .TryGetValue(spawnPrefabOnCast, local6) //(TKey key, TValue& item)

		        if (boolean3 != False)

		            System.Boolean boolean4 = .HasComponent<ProjectM.ChangeBloodOnGameplayEvent>(local6) //(Entity entity)

		            if (boolean4 != False)

		                Unity.Entities.DynamicBuffer`1<ProjectM.ChangeBloodOnGameplayEvent> buffer = .GetBuffer<ProjectM.ChangeBloodOnGameplayEvent>(local6) //(Entity entity)

		                T item3 = .Item
		                  = .
		                RandomLocalizationKeys randomLocalizationKeys = gameDataSystem.RandomLocalizationKeys
		                StunLocalization.LocalizationKey bloodConsumableKey = randomLocalizationKeys.BloodConsumableKey
		                StunLocalization.LocalizedKeyValue[] local25 = new StunLocalization.LocalizedKeyValue[2]

		                StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		                local25[0] = constant46
		                local25[0] = local29
		                local25[0] = local30
		                local25[0] = local31

		                StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		                local25[8] = constant51
		                local25[8] = local35
		                local25[8] = local36
		                local25[8] = local37

		                System.Boolean boolean5 = .Set(bloodConsumableKey, local25) //(LocalizationKey key, LocalizedKeyValue[] values)
		                return True
		            endif
                    
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static System.Nullable`1<ProjectM.UI.UnlockInfo> TryGetUnlockInfo(Unity.Entities.EntityManager entityManager, System.Nullable`1<Unity.Entities.Entity> localPlayer, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabCollectionSystem prefabCollectionSystem, ProjectM.PrefabGUID prefabGUID)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0
		System.Collections.Generic.List`1<ProjectM.AssetGuid> list = new System.Collections.Generic.List`1<ProjectM.AssetGuid>()

		list..ctor()

		Unity.Entities.Entity item = .Item

		System.Boolean boolean = .HasComponent<ProjectM.ProgressionBookRecipeElement>(item) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookRecipeElement> buffer = .GetBuffer<ProjectM.ProgressionBookRecipeElement>()

		    Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)

		        ProjectM.ProgressionBookRecipeElement current = .Current
		          = prefabCollectionSystem.
		        ProjectM.PrefabGUID local17 = current.Recipe

		        System.Boolean boolean3 = .TryGetValue(local17, local5) //(TKey key, TValue& item)

		        if (boolean3 != False)

		            Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer2 = .GetBuffer<ProjectM.RecipeOutputBuffer>()

		            System.Int32 length = .Length

		            if (length > 0)
		                ulong local22 = 0

		                ProjectM.RecipeOutputBuffer item2 = .Item

		                ProjectM.ManagedDataRegistry managedDataRegistry = prefabCollectionSystem.ManagedDataRegistry
		                ProjectM.PrefabGUID local26 = item2.Guid

		                System.Boolean boolean4 = .TryGet<ProjectM.ManagedItemData>(local26, local6) //(PrefabGUID prefabGUID, T& component)

		                if (boolean4 != False)
		                      = local6.

		                    list.Add()
		                endif
                        
		                local6 += 1

		                .Dispose()

		                if (constant75 != 0)
                            goto INSN_182B8F7D5
                        endif

		                if (local6 == 0)
                            goto INSN_182B8F607
                        endif
		                System.Int32 -1 = 4294967295
		            endif
                    

		            System.Boolean boolean5 = .HasComponent<ProjectM.ProgressionBookBlueprintElement>(item) //(Entity entity)

		            if (boolean5 == False)
                        goto INSN_182B8F758
                    endif

		            Unity.Entities.DynamicBuffer`1<ProjectM.ProgressionBookBlueprintElement> buffer3 = .GetBuffer<ProjectM.ProgressionBookBlueprintElement>()

		            Unity.Collections.NativeArray`1/Enumerator<T> enumerator2 = .GetEnumerator()

		            System.Boolean boolean6 = .MoveNext()

		            if (boolean6 == False)
                        goto INSN_182B8F721
                    endif

		            ProjectM.ProgressionBookBlueprintElement current2 = .Current
		            ProjectM.PrefabGUID local37 = current2.Blueprint

		            ProjectM.ManagedDataRegistry managedDataRegistry2 = prefabCollectionSystem.ManagedDataRegistry
		            System.Int32 local40 = local37.GuidHash

		            System.Boolean boolean7 = .TryGet<ProjectM.ManagedBlueprintData>()

		            if (boolean7 == False)
                        goto INSN_182B8F680
                    endif
		              = local6.

		            list.Add()

		            INSN_182B8F721:

		            .Dispose()

		            if (constant108 != 0)
                        goto INSN_182B8F7F0
                    endif

		            INSN_182B8F758:
		            ulong local44 = 0
		            return constant107

		            ..ctor(list) //(T value)
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_182B8F7D5:
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_182B8F7F0:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static ProjectM.AssetGuid TryGetItemName(ProjectM.GameDataSystem gameDataSystem, Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, ProjectM.PrefabGUID id)

		Unity.Entities.Entity item = id.Item

		ProjectM.ManagedDataRegistry managedDataRegistry = entityManager.ManagedDataRegistry

		System.Boolean boolean = entityManager.TryGet<ProjectM.ManagedTechData>()

		if (boolean != False)

		    if ( != 0)
		          = boolean.
		        gameDataSystem. = 
		        return gameDataSystem
		    endif
            

		    System.Boolean boolean2 = entityManager.HasComponent<ProjectM.TechUnlockRecipeBuffer>(item) //(Entity entity)

		    if (boolean2 != False)
                goto INSN_182B8CBBF
            endif

		    ProjectM.ManagedDataRegistry managedDataRegistry2 = entityManager.ManagedDataRegistry

		    System.Boolean boolean3 = entityManager.TryGet<ProjectM.ManagedBlueprintData>()

		    if (boolean3 != False)
                goto INSN_182B8CBB6
            endif

		    ProjectM.ManagedDataRegistry managedDataRegistry3 = entityManager.ManagedDataRegistry

		    System.Boolean boolean4 = entityManager.TryGet<ProjectM.ManagedItemData>()

		    if (boolean4 != False)
                goto INSN_182B8CBAD
            endif

		    System.Boolean boolean5 = entityManager.HasComponent<ProjectM.RecipeOutputBuffer>(item) //(Entity entity)

		    if (boolean5 == False)
                goto INSN_182B8CD1C
            endif

		    Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer = entityManager.GetBuffer<ProjectM.RecipeOutputBuffer>(item) //(Entity entity)

		    ProjectM.ManagedDataRegistry managedDataRegistry4 = entityManager.ManagedDataRegistry
		    ulong local21 = 0

		    ProjectM.RecipeOutputBuffer item2 = entityManager.Item
		    ProjectM.PrefabGUID local23 = item2.Guid

		    System.Boolean boolean6 = entityManager.TryGet<ProjectM.ManagedItemData>()

		    if (boolean6 == False)
                goto INSN_182B8CD1C
            endif

		    INSN_182B8CBAD:

		    INSN_182B8CBB6:

		    INSN_182B8CBBF:

		    Unity.Entities.DynamicBuffer`1<ProjectM.TechUnlockRecipeBuffer> buffer2 = entityManager.GetBuffer<ProjectM.TechUnlockRecipeBuffer>()

		    Unity.Entities.DynamicBuffer`1<ProjectM.TechUnlockBlueprintBuffer> buffer3 = entityManager.GetBuffer<ProjectM.TechUnlockBlueprintBuffer>()

		    System.Int32 length = entityManager.Length

		    System.Int32 length2 = entityManager.Length

		    if (length2 <= 0)
                goto INSN_182B8CD1C
            endif

		    ProjectM.ManagedDataRegistry managedDataRegistry5 = entityManager.ManagedDataRegistry
		    ulong local31 = 0

		    ProjectM.TechUnlockBlueprintBuffer item3 = entityManager.Item
		    ProjectM.PrefabGUID local33 = item3.Guid

		    System.Boolean boolean7 = entityManager.TryGet<ProjectM.ManagedBlueprintData>()

		    if (boolean7 == False)
                goto INSN_182B8CD1C
            endif
		      = boolean7.
		    ulong local35 = 0

		    ProjectM.TechUnlockRecipeBuffer item4 = entityManager.Item
		    ProjectM.PrefabGUID local37 = item4.Guid

		    Unity.Entities.Entity item5 = id.Item

		    Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer4 = id.GetBuffer<ProjectM.RecipeOutputBuffer>()

		    System.Int32 length3 = id.Length

		    if (length3 <= 0)
                goto INSN_182B8CD1C
            endif

		    ProjectM.ManagedDataRegistry managedDataRegistry6 = entityManager.ManagedDataRegistry
		    ulong local43 = 0

		    ProjectM.RecipeOutputBuffer item6 = entityManager.Item
		    ProjectM.PrefabGUID local45 = item6.Guid

		    System.Boolean boolean8 = entityManager.TryGet<ProjectM.ManagedItemData>()

		    if (boolean8 == False)
                goto INSN_182B8CD1C
            endif
		      = boolean8.

		    INSN_182B8CD1C:

		    [instruction error - managed method being called is null]
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static System.Nullable`1<ProjectM.UI.StatsInfo> TryGetStatsInfo(Unity.Entities.EntityManager entityManager, System.Nullable`1<Unity.Entities.Entity> localPlayer, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabCollectionSystem prefabCollectionSystem, ProjectM.PrefabGUID prefabGUID)
		. = 18446744073709551614
		ulong local5 = 0
		ulong local6 = 0

		Unity.Entities.Entity item = .Item

		System.Boolean boolean = .HasComponent<ProjectM.RecipeData>(item) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer = .GetBuffer<ProjectM.RecipeOutputBuffer>()

		    System.Int32 length = .Length

		    if (length > 0)
		        ulong local13 = 0

		        ProjectM.RecipeOutputBuffer item2 = .Item
		        ProjectM.PrefabGUID local15 = item2.Guid

		        Unity.Entities.Entity item3 = .Item
		    endif
            

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.EquippableData>()

		    if (boolean2 == False)
                goto INSN_182B8F0C5
            endif

		    Unity.Entities.Entity item4 = .Item
		    ulong local19 = 0
		    System.Collections.Generic.List`1<System.Collections.Generic.KeyValuePair`2<ProjectM.AssetGuid,System.Single>> list = new System.Collections.Generic.List`1<System.Collections.Generic.KeyValuePair`2<ProjectM.AssetGuid,System.Single>>()

		    list..ctor()

		    System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.MaxHealthBuff>()
		    ulong local22 = 0

		    if (boolean3 == False)
                goto INSN_182B8EE76
            endif

		    if (local6 <= local22)
                goto INSN_182B8EE76
            endif
		    ProjectM.PrefabGUID castleRoomPrefabGUID = prefabCollectionSystem.CastleRoomPrefabGUID
		    System.Int32 4 = 4

		    StunLocalization.LocalizationKey localizationKey = .GetLocalizationKey()
		    ulong local26 = 0

		    ..ctor()

		    list.Add(local26) //(T item)
		    System.Int64 local29 = 1

		    INSN_182B8EE76:

		    System.Boolean boolean4 = .HasComponent<ProjectM.ModifyUnitStatBuff_DOTS>(item) //(Entity entity)

		    if (boolean4 == False)
                goto INSN_182B8F060
            endif

		    Unity.Entities.DynamicBuffer`1<ProjectM.ModifyUnitStatBuff_DOTS> buffer2 = .GetBuffer<ProjectM.ModifyUnitStatBuff_DOTS>()

		    Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean5 = .MoveNext()

		    if (boolean5 == False)
                goto INSN_182B8F020
            endif

		    T current = .Current

		    if (boolean5 == False)
                goto INSN_182B8EF10
            endif
		    System.Int64 local38 = 1
		    ProjectM.PrefabGUID castleRoomPrefabGUID2 = prefabCollectionSystem.CastleRoomPrefabGUID

		    StunLocalization.LocalizationKey localizationKey2 = .GetLocalizationKey()

		    if (local37 > 54)
                goto INSN_182B8EFF3
            endif
		    castleRoomPrefabGUID2 += constant80

		    ProjectM.UI.GameplayHelper.AddOrMergeStatEntry()

		    INSN_182B8EFF3:

		    if (local37 == 59)
                goto INSN_182B8F010
            endif

		    if (local37 != 62)
                goto INSN_182B8EF10
            endif

		    INSN_182B8F010:

		    INSN_182B8F020:

		    .Dispose()

		    if (local49 != 0)
                goto INSN_182B8F0FF
            endif

		    INSN_182B8F060:

		    if (local38 == 0)
                goto INSN_182B8F0C5
            endif
		    ulong local50 = 0

		    ..ctor(list) //(T value)
		    return constant99

		    INSN_182B8F0C5:
		    ulong local51 = 0
		    throw new System.NullReferenceException()

		    INSN_182B8F0FF:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static System.Void AddOrMergeStatEntry(System.Collections.Generic.List`1<System.Collections.Generic.KeyValuePair`2<ProjectM.AssetGuid,System.Single>> statsList, StunLocalization.LocalizationKey key, System.Single value, System.Int32 digits, System.Single modifier)

		if (constant1 == 0)
		endif
        
		ulong local5 = 0
		System.Int32 _size = statsList._size

		if (local5 >= _size)
            goto INSN_182B89F71
        endif
		ulong local7 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		T[] _items = statsList._items
		ulong local9 = 0
		T t = _items[local5]

		System.Boolean boolean = ProjectM.AssetGuid.op_Equality()

		if (boolean != False)
            goto INSN_182B89EA0
        endif
		local5 += 1
		local5 += 20

		INSN_182B89EA0:
		ulong local12 = 0

		System.ThrowHelper.ThrowArgumentOutOfRangeException()
		System.Int32 0 = 0
		T[] _items2 = statsList._items
		T t2 = _items2[]
		  = value * .
		ulong local16 = 0

		..ctor(key, local9) //(TKey key, TValue value)

		statsList.set_Item(local5, local9) //(Int32 index, T value)
		return

		INSN_182B89F71:
		  =  * .
		ulong local18 = 0
		System.Int32 1 = 1

		System.Double double = System.Math.Round(local18, 1) //(Double value, Int32 digits)

		..ctor()

		statsList.Add()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static System.Boolean ShouldMerge(System.Collections.Generic.List`1<System.Collections.Generic.KeyValuePair`2<ProjectM.AssetGuid,System.Single>> statsList, ProjectM.AssetGuid assetGuid, System.Int32& index)
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 _size = statsList._size

		if (local4 < _size)
		    ulong local7 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = statsList._items
		    T t = _items[local5]

		    System.Boolean boolean = ProjectM.AssetGuid.op_Equality()

		    if (boolean == False)
		        local3 += 1
		        local5 += 20
		    endif
            
		    index.m_value = local3
		    System.Int64 local13 = 1
		    return local13
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static System.Nullable`1<ProjectM.UI.ItemSetInfo> TryGetItemSet(Unity.Entities.EntityManager entityManager, System.Nullable`1<Unity.Entities.Entity> localPlayer, ProjectM.GameDataSystem gameDataSystem, ProjectM.PrefabCollectionSystem prefabCollectionSystem, ProjectM.PrefabGUID prefabGUID)
		. = 18446744073709551614
		ulong local6 = 0
		ulong local7 = 0

		Unity.Entities.Entity item = .Item

		System.Boolean boolean = .HasComponent<ProjectM.RecipeData>(item) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer = .GetBuffer<ProjectM.RecipeOutputBuffer>()

		    System.Int32 length = .Length

		    if (length > 0)
		        ulong local14 = 0

		        ProjectM.RecipeOutputBuffer item2 = .Item
		        ProjectM.PrefabGUID local16 = item2.Guid

		        Unity.Entities.Entity item3 = .Item
		    endif
            

		    if ( == local7)
                goto INSN_182B8DD49
            endif

		    Unity.Entities.Entity value = gameDataSystem.Value

		    System.Boolean boolean2 = .Exists(value) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_182B8DD49
            endif

		    Unity.Entities.Entity value2 = .Value

		    System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equipment>()

		    if (boolean3 == False)
                goto INSN_182B8DD49
            endif

		    System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.EquippableData>()

		    if (boolean4 == False)
                goto INSN_182B8DD49
            endif

		    System.Boolean boolean5 = .HasValue()

		    if (boolean5 == False)
                goto INSN_182B8DD49
            endif

		    ..ctor(3) //(Allocator allocator)

		    Unity.Entities.Entity item4 = .Item

		    Unity.Entities.DynamicBuffer`1<ProjectM.EquipmentSet> buffer2 = .GetBuffer<ProjectM.EquipmentSet>()

		    [instruction error - managed method being called is null]

		    System.Int32 length2 = .Length

		    if (length2 <= 0)
                goto INSN_182B8D526
            endif

		    Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean6 = .MoveNext()

		    if (boolean6 == False)
                goto INSN_182B8D4BB
            endif

		    T current = .Current

		    [instruction error - managed method being called is null]

		    if (current == 0)
                goto INSN_182B8D400
            endif

		    .Add()

		    INSN_182B8D4BB:
		    local7 += 1
		    ulong local40 = 0

		    .Dispose()

		    if (constant124 != 0)
                goto INSN_182B8DD7B
            endif

		    if (local7 == 0)
                goto INSN_182B8D526
            endif
		    System.Int32 -1 = 4294967295

		    INSN_182B8D526:

		    ..ctor(3) //(Allocator allocator)

		    ..ctor(3) //(Allocator allocator)

		    .GetAllEquipmentEntities(local6) //(NativeList`1 equipment)

		    System.Int32 length3 = .Length

		    if (length3 <= 0)
                goto INSN_182B8D6A3
            endif

		    Unity.Entities.Entity item5 = .Item

		    System.Boolean boolean7 = .HasComponent<ProjectM.EquippableData>(item5) //(Entity entity)

		    if (boolean7 == False)
                goto INSN_182B8D686
            endif

		    Unity.Entities.Entity item6 = .Item

		    ProjectM.EquippableData componentData = .GetComponentData<ProjectM.EquippableData>()
		    ProjectM.AssetGuid sCTBrokenText = componentData.SCTBrokenText
		    ProjectM.Item_DurabilitySettings durabilitySettings = componentData.DurabilitySettings

		    [instruction error - managed method being called is null]

		    if (durabilitySettings != 0)
                goto INSN_182B8D686
            endif

		    [instruction error - managed method being called is null]

		    if (durabilitySettings == 0)
                goto INSN_182B8D686
            endif

		    Unity.Entities.Entity item7 = .Item

		    .Add()

		    INSN_182B8D686:
		    local40 += 1

		    System.Int32 length4 = .Length

		    INSN_182B8D6A3:
		    ulong local55 = 0
		    System.Collections.Generic.List`1<System.Collections.Generic.KeyValuePair`2<ProjectM.AssetGuid,System.Boolean>> list = new System.Collections.Generic.List`1<System.Collections.Generic.KeyValuePair`2<ProjectM.AssetGuid,System.Boolean>>()

		    list..ctor()

		    Unity.Collections.NativeArray`1/Enumerator<T> enumerator2 = .GetEnumerator()

		    System.Boolean boolean8 = .MoveNext()

		    if (boolean8 == False)
                goto INSN_182B8D9B6
            endif

		    ProjectM.PrefabGUID current2 = .Current
		    System.Int32 local61 = current2.GuidHash

		    ProjectM.ManagedDataRegistry managedDataRegistry = .ManagedDataRegistry

		    System.Boolean boolean9 = .TryGet<ProjectM.ManagedItemData>()

		    if (boolean9 == False)
                goto INSN_182B8D740
            endif

		    System.Boolean boolean10 = .TryGetValue(local61, local7) //(TKey key, TValue& item)

		    if (boolean10 == False)
                goto INSN_182B8D740
            endif
		    ulong local67 = 0

		    Unity.Collections.NativeArray`1/Enumerator<T> enumerator3 = .GetEnumerator()

		    System.Boolean boolean11 = .MoveNext()

		    if (boolean11 == False)
                goto INSN_182B8D8AF
            endif

		    Unity.Entities.Entity current3 = .Current

		    ProjectM.PrefabGUID componentData2 = .GetComponentData<ProjectM.PrefabGUID>(current3) //(Entity entity)
		    System.Int32 local73 = componentData2.GuidHash

		    ProjectM.PrefabGUID componentData3 = .GetComponentData<ProjectM.PrefabGUID>(local7) //(Entity entity)

		    if (local73 != componentData3)
                goto INSN_182B8D830
            endif
		    local41 += 1

		    INSN_182B8D8AF:
		    local41 += 1

		    .Dispose()

		    if (constant201 != 0)
                goto INSN_182B8DD86
            endif

		    if (local41 == 0)
                goto INSN_182B8D91A
            endif
		    System.Int32 local77 = local41 - 1

		    INSN_182B8D91A:
		      = local7.
		    ulong local78 = 0

		    ..ctor()

		    list.Add(local78) //(T item)

		    INSN_182B8D9B6:
		    local77 += 1

		    .Dispose()

		    if (constant215 != 0)
                goto INSN_182B8DDA5
            endif

		    if (local77 == 0)
                goto INSN_182B8DA17
            endif
		    System.Int32 local81 = local77 - 1
		    local77 = local81
		    if ( == 680) local77 = local81

		    INSN_182B8DA17:

		    Unity.Entities.DynamicBuffer`1<ProjectM.EquipmentSetElements> buffer3 = .GetBuffer<ProjectM.EquipmentSetElements>()
		    System.Collections.Generic.List`1<System.Collections.Generic.KeyValuePair`2<ProjectM.DescriptionWrapper,System.Int32>> list2 = new System.Collections.Generic.List`1<System.Collections.Generic.KeyValuePair`2<ProjectM.DescriptionWrapper,System.Int32>>()

		    list2..ctor()

		    System.Int32 length5 = .Length

		    if (length5 <= 0)
                goto INSN_182B8DC6B
            endif

		    Unity.Collections.NativeArray`1/Enumerator<T> enumerator4 = .GetEnumerator()

		    System.Boolean boolean12 = .MoveNext()

		    if (boolean12 == False)
                goto INSN_182B8DC3C
            endif

		    ProjectM.EquipmentSetElements current4 = .Current

		    Unity.Entities.Entity item8 = .Item

		    System.Boolean boolean13 = EntityManagerExtensions.TryGetComponentData<ProjectM.Description>()

		    if (boolean13 == False)
                goto INSN_182B8DAD0
            endif
		    ulong local93 = 0
		    System.Int32 local96 = current4.RequiredItemsInSet

		    ..ctor()

		    list2.Add(local93) //(T item)

		    INSN_182B8DC3C:

		    .Dispose()

		    if (constant254 != 0)
                goto INSN_182B8DDBB
            endif

		    INSN_182B8DC6B:

		    .Dispose()

		    .Dispose()

		    .Dispose()
		    ulong local98 = 0

		    ..ctor()
		    return constant267

		    INSN_182B8DD49:
		    ulong local99 = 0
		    throw new System.NullReferenceException()

		    INSN_182B8DD7B:

		    INSN_182B8DD86:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_182B8DDA5:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_182B8DDBB:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static System.Single GetAvaragePlayerLevel(ProjectM.Equipment equipment)

		System.Single fullLevel = equipment.GetFullLevel()
		ulong local3 = 0
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static Unity.Entities.Entity GetLocalPlayer(Unity.Entities.EntityQuery localPlayerQuery)
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Controller> nativeArray = .ToComponentDataArray<ProjectM.Controller>()

		if ( > local1)
		      = .

		    System.Boolean boolean = .TryGetSyncedEntity(local1) //(Entity& entity)

		    if (boolean != False)
		    else
		    endif
            
		    throw new System.MissingMethodException()

		    if (constant15 != 0)
                goto INSN_182B8A690
            endif

		    if (local11 == 0)
                goto INSN_182B8A674
            endif
		    System.UInt32 local13 = local11 - 1

		    if ( != 70)
                goto INSN_182B8A674
            endif

		    INSN_182B8A674:
		    ulong local14 = 0

		    [instruction error - managed method being called is null]
		    return local1

		    INSN_182B8A690:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static System.Boolean HasBuff(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target, ProjectM.PrefabGUID buff, Unity.Entities.Entity& buffEntity)
		System.Int32 local5 = buff.GuidHash
		ulong local6 = 0
		ulong local7 = 0
		ulong local8 = 0

		System.Boolean boolean = .HasComponent<ProjectM.AttachedBuffer>(target) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer = .GetBuffer<ProjectM.AttachedBuffer>()

		    Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)

		        T current = .Current
		          = .

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()

		        if (boolean3 != False)

		            [instruction error - managed method being called is null]

		            if (boolean3 != False)
		                buffEntity.Index = 0
		                local7 += 1
		            else
		                local7 += 1
		            endif
                    

		            .Dispose()

		            if (constant36 != 0)
                        goto INSN_182B8B19B
                    endif

		            if (local7 == 0)
                        goto INSN_182B8B180
                    endif
		            System.Int32 -1 = 4294967295

		            if ( != 130)
                        goto INSN_182B8B180
                    endif
		            return local8
		        endif
                
		        ulong local23 = 0

		        [instruction error - managed method being called is null]
		        buffEntity.Index = boolean
		        ulong local24 = 0
		        return local24

		        INSN_182B8B19B:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static System.Nullable`1<ProjectM.UI.ItemLevel> TryGetItemLevel(Unity.Entities.EntityManager entityManager, ProjectM.PrefabCollectionSystem prefabCollectionSystem, ProjectM.PrefabGUID prefabGUID)
		ulong local4 = 0
		  = prefabGUID.

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent<ProjectM.RecipeData>()

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer = .GetBuffer<ProjectM.RecipeOutputBuffer>()

		        System.Int32 length = .Length

		        if (length > 0)
		              = prefabGUID.
		            ulong local9 = 0

		            ProjectM.RecipeOutputBuffer item = .Item
		            ProjectM.PrefabGUID local11 = item.Guid

		            Unity.Entities.Entity item2 = .Item
		        else
		        endif
                

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.WeaponLevelSource>()

		        if (boolean3 != False)
                    goto INSN_182B8C8D0
                endif

		        System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.ArmorLevelSource>()

		        if (boolean4 != False)
                    goto INSN_182B8C898
                endif

		        System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.SpellLevelSource>()

		        if (boolean5 != False)
                    goto INSN_182B8C85F
                endif
		    endif
            
		    ulong local16 = 0
		    entityManager. = local16
		    return entityManager

		    INSN_182B8C85F:

		    ..ctor()

		    INSN_182B8C898:

		    ..ctor()

		    INSN_182B8C8D0:

		    ..ctor()
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static System.Nullable`1<ProjectM.UI.ItemLevel> TryGetItemLevel(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity prefab)

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.WeaponLevelSource>()

		if (boolean == False)

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.ArmorLevelSource>()

		    if (boolean2 == False)

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.SpellLevelSource>()

		        if (boolean3 == False)
		        else
		        else
		        else
		        endif
                
		        ulong local7 = 0

		        prefab..ctor()
		    endif
            
		    entityManager. = local7
		    return entityManager



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static ProjectM.EquipmentType GetEquipmentType(System.Int32 itemIndex)

		if (itemIndex <= 7)
		    itemIndex += constant2
		    System.Int64 local1 = 1
		    return local1
		    System.Int64 local2 = 5
		    return local2
		    System.Int64 local3 = 4
		    return local3
		    System.Int64 local4 = 9
		    return local4
		    System.Int64 local5 = 2
		    return local5
		    System.Int64 local6 = 8
		    return local6
		    ulong local7 = 0
		    return local7
		endif
        
		System.Int64 local8 = 3
		return local8
		il2cppMethodInfo += 
		System.Int64 local11 = 0xB8A40F02
		itemIndex += local11



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static ProjectM.EquipmentType GetArmorSlotEquipmentType(System.Int32 itemIndex)

		if (itemIndex != 0)

		    if (itemIndex != 0)

		        if (itemIndex != 0)

		            if (itemIndex == 1)
		                return 
		            endif
                    
		            System.Int64 local1 = 4
		            return local1
		        endif
                
		        System.Int64 local2 = 5
		        return local2
		    endif
            
		    System.Int64 local3 = 1
		    return local3
		endif
        
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor("Invalid Argument!", "itemIndex") //(String message, String paramName)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static ProjectM.EquipmentType GetWeaponSlotEquipmentType(System.Int32 itemIndex)

		if (itemIndex == 0)
		    return 
		endif
        

		if (itemIndex != 1)
            goto INSN_182B8AEBD
        endif
		return 

		INSN_182B8AEBD:
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor("Invalid Argument!", "itemIndex") //(String message, String paramName)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static ProjectM.EquipmentType GetCloakSlotEquipmentType(System.Int32 itemIndex)

		if (itemIndex == 0)
		    return 
		endif
        
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor("Invalid Argument!", "itemIndex") //(String message, String paramName)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static ProjectM.EquipmentType GetHeadSlotEquipmentType(System.Int32 itemIndex)

		if (itemIndex == 0)
		    ulong local1 = 0
		    return local1
		endif
        
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor("Invalid Argument!", "itemIndex") //(String message, String paramName)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	static ProjectM.EquipmentType GetGrimoireSlotEquipmentType(System.Int32 itemIndex)

		if (itemIndex == 0)
		    return 
		endif
        
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor("Invalid Argument!", "itemIndex") //(String message, String paramName)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.GameplayHelper
	System.Void .ctor()

		base..ctor()
		return


