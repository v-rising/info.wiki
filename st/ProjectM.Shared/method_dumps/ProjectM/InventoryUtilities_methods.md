Type: InventoryUtilities


	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean TryGetInventory(ProjectM.Scripting.ClientGameManager clientGameManager, Unity.Entities.Entity entity, Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>& inventory)
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean boolean = .HasComponent<ProjectM.InventoryBuffer>(entity) //(Entity entity)

		if (boolean == False)

		    System.Boolean boolean2 = .TryGetBuffer<ProjectM.InventoryBuffer>(entity, local4) //(Entity entity, DynamicBuffer`1& output)

		    if (boolean2 == False)
                goto INSN_1818B3B0D
            endif

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		    System.Boolean boolean3 = .HasComponent<ProjectM.InventoryBuffer>(syncedEntityOrNull) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_1818B3B0D
            endif
		endif
        

		System.Boolean boolean4 = clientGameManager.TryGetBuffer<ProjectM.InventoryBuffer>(entity, local3) //(Entity entity, DynamicBuffer`1& output)

		if (boolean4 == False)
            goto INSN_1818B3B0D
        endif

		Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray(local3) //(Allocator allocator)

		INSN_1818B3B0D:
		ulong local12 = 0
		inventory.m_Buffer = local12
		inventory. = local12
		return local12



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean TryGetInventoryEntity(ProjectM.Scripting.ClientGameManager clientGameManager, Unity.Entities.Entity entity, Unity.Entities.Entity& inventoryEntity)
		ulong local3 = 0

		System.Boolean boolean = clientGameManager.HasComponent<ProjectM.InventoryBuffer>(entity) //(Entity entity)

		if (boolean == False)

		    System.Boolean boolean2 = clientGameManager.TryGetComponent<ProjectM.InventoryOwner>(entity, local3) //(Entity entity, T& component)

		    if (boolean2 != False)

		        Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		        System.Boolean boolean3 = clientGameManager.HasComponent<ProjectM.InventoryBuffer>(syncedEntityOrNull) //(Entity entity)

		        if (boolean3 != False)
                    goto INSN_1818B384B
                endif
		    endif
            
		    ulong local9 = 0
		    inventoryEntity.Index = local9
		    return local9
		endif
        
		inventoryEntity.Index = entity
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean TryGetInventory(ProjectM.Scripting.ServerGameManager serverGameManager, Unity.Entities.Entity entity, Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>& inventory)
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean boolean = .HasComponent<ProjectM.InventoryBuffer>(entity) //(Entity entity)

		if (boolean == False)

		    System.Boolean boolean2 = .TryGetBuffer<ProjectM.InventoryBuffer>(entity, local4) //(Entity entity, DynamicBuffer`1& output)

		    if (boolean2 == False)
                goto INSN_1818B4071
            endif

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		    System.Boolean boolean3 = .HasComponent<ProjectM.InventoryBuffer>(syncedEntityOrNull) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_1818B4071
            endif
		endif
        

		System.Boolean boolean4 = serverGameManager.TryGetBuffer<ProjectM.InventoryBuffer>(entity, local3) //(Entity entity, DynamicBuffer`1& output)

		if (boolean4 != False)
            goto INSN_1818B407C
        endif

		INSN_1818B4071:
		ulong local11 = 0
		inventory.m_Buffer = local11
		inventory. = local11

		INSN_1818B407C:

		Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray(local3) //(Allocator allocator)
		inventory.m_Buffer = constant29
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean TryGetInventoryEntity(ProjectM.Scripting.ServerGameManager serverGameManager, Unity.Entities.Entity entity, Unity.Entities.Entity& inventoryEntity)
		ulong local3 = 0

		System.Boolean boolean = serverGameManager.HasComponent<ProjectM.InventoryBuffer>(entity) //(Entity entity)

		if (boolean == False)

		    System.Boolean boolean2 = serverGameManager.TryGetComponent<ProjectM.InventoryOwner>(entity, local3) //(Entity entity, T& component)

		    if (boolean2 != False)

		        Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		        System.Boolean boolean3 = serverGameManager.HasComponent<ProjectM.InventoryBuffer>(syncedEntityOrNull) //(Entity entity)

		        if (boolean3 != False)
                    goto INSN_1818B391B
                endif
		    endif
            
		    ulong local9 = 0
		    inventoryEntity.Index = local9
		    return local9
		endif
        
		inventoryEntity.Index = entity
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean TryGetInventory(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>& inventory)
		ulong local3 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventoryEntity()

		if (boolean != False)

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetBuffer<ProjectM.InventoryBuffer>()

		    if (boolean2 != False)

		        Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray(local3) //(Allocator allocator)
		        inventory.m_Buffer = constant14
		        return True
		    endif
            
		    ulong local9 = 0
		    inventory.m_Buffer = local9
		    inventory. = local9
		    return local9



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean TryGetInventoryWithoutCopy(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.InventoryBuffer>& inventory)
		ulong local3 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventoryEntity()

		if (boolean != False)

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetBuffer<ProjectM.InventoryBuffer>()

		    if (boolean2 != False)
		        inventory.m_Buffer = local3
		        return True
		    endif
            
		    ulong local8 = 0
		    inventory.m_Buffer = local8
		    inventory. = local8
		    return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean TryGetInventoryEntity(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, Unity.Entities.Entity& inventoryEntity)
		ulong local3 = 0

		System.Boolean boolean = .HasComponent<ProjectM.InventoryBuffer>(entity) //(Entity entity)

		if (boolean == False)

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.InventoryOwner>()

		    if (boolean2 != False)

		        Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		        System.Boolean boolean3 = .HasComponent<ProjectM.InventoryBuffer>(syncedEntityOrNull) //(Entity entity)

		        if (boolean3 != False)
                    goto INSN_1818B3779
                endif
		    endif
            
		    ulong local9 = 0
		    inventoryEntity.Index = local9
		    return local9
		endif
        
		inventoryEntity.Index = entity
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean TryGetInventory(Unity.Entities.BufferFromEntity`1<ProjectM.InventoryBuffer> getInventoryBuffer, ProjectM.InventoryOwner inventoryOwner, Unity.Entities.Entity entity, Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>& inventory)
		ulong local4 = 0
		  = getInventoryBuffer.
		System.Int32 version = inventoryOwner.ExternalInventoryEntity._Entity.Version

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		    System.Boolean boolean2 = .HasComponent(syncedEntityOrNull) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_1818B3C30
            endif
		endif
        

		System.Boolean boolean3 = getInventoryBuffer.HasComponent(entity) //(Entity entity)

		if (boolean3 != False)
            goto INSN_1818B3C3B
        endif

		INSN_1818B3C30:
		ulong local13 = 0
		inventory.m_Buffer = local13
		inventory. = local13

		INSN_1818B3C3B:

		Unity.Entities.DynamicBuffer`1<T> item = .Item

		Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()
		inventory.m_Buffer = constant27
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean TryGetInventoryEntity(Unity.Entities.BufferFromEntity`1<ProjectM.InventoryBuffer> getInventoryBuffer, ProjectM.InventoryOwner inventoryOwner, Unity.Entities.Entity entity, Unity.Entities.Entity& inventoryEntity)

		System.Boolean boolean = getInventoryBuffer.HasComponent(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		    System.Boolean boolean2 = getInventoryBuffer.HasComponent(syncedEntityOrNull) //(Entity entity)

		    if (boolean2 == False)
		        ulong local8 = 0
		        inventoryEntity.Index = local8
		    else
		        inventoryEntity.Index = entity
		    endif
            
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean TryGetInventory(Unity.Entities.BufferFromEntity`1<ProjectM.InventoryBuffer> getInventoryBuffer, Unity.Entities.ComponentDataFromEntity`1<ProjectM.InventoryOwner> getInventoryOwner, Unity.Entities.Entity entity, Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>& inventory)
		ulong local4 = 0
		Unity.Entities.LookupCache m_Cache = getInventoryOwner.m_Cache
		  = getInventoryBuffer.
		ulong local8 = 0

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean == False)

		    System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_1818B3E12
            endif

		    T item = .Item
		      = .

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		    System.Boolean boolean3 = .HasComponent(syncedEntityOrNull) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_1818B3E12
            endif
		endif
        

		System.Boolean boolean4 = getInventoryBuffer.HasComponent(entity) //(Entity entity)

		if (boolean4 != False)
            goto INSN_1818B3E1D
        endif

		INSN_1818B3E12:
		ulong local17 = 0
		inventory.m_Buffer = local17
		inventory. = local17

		INSN_1818B3E1D:

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()
		inventory.m_Buffer = constant35
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean TryGetInventoryEntity(Unity.Entities.BufferFromEntity`1<ProjectM.InventoryBuffer> getInventoryBuffer, Unity.Entities.ComponentDataFromEntity`1<ProjectM.InventoryOwner> getInventoryOwner, Unity.Entities.Entity entity, Unity.Entities.Entity& inventoryEntity)
		ulong local4 = 0

		System.Boolean boolean = getInventoryBuffer.HasComponent(entity) //(Entity entity)

		if (boolean == False)

		    System.Boolean boolean2 = getInventoryOwner.HasComponent(entity) //(Entity entity)

		    if (boolean2 != False)

		        T item = .Item
		          = .

		        Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		        System.Boolean boolean3 = getInventoryBuffer.HasComponent(syncedEntityOrNull) //(Entity entity)

		        if (boolean3 != False)
                    goto INSN_1818B36A2
                endif
		    endif
            
		    ulong local12 = 0
		    inventoryEntity.Index = local12
		else
		    inventoryEntity.Index = entity
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Int32 GetItemAmount(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, ProjectM.PrefabGUID type)
		ulong local3 = 0
		System.Int32 local4 = type.GuidHash

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory(entityManager, entity, local3) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		if (boolean != False)
		    ulong local7 = 0

		    if (local3 > 0)

		        [instruction error - managed method being called is null]

		        if (local3 != 0)
		        endif
                
		        local3 += 24

		        if (local3 == 0)
		        endif
                
		        return local7
		    endif
            
		    ulong local9 = 0
		    return local9



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Int32 GetItemAmount(Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer> inventory, ProjectM.PrefabGUID type)
		System.Int32 m_Length = inventory.m_Length
		ulong local3 = 0
		System.Int32 local4 = type.GuidHash

		if (m_Length > 0)
		    //UNKNOWN CLASS OFFSET READ HERE

		    [instruction error - managed method being called is null]

		    if ( != 0)
		    endif
            
		     += 24

		    if ( == 0)
		    endif
            
		    return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean HasItemInInventory2(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity workstation, Unity.Entities.Entity inventoryOwner, ProjectM.PrefabGUID type, System.Int32 stacks, System.Int32& amount)
		System.Int32 local6 = type.GuidHash
		ulong local7 = 0
		ulong local10 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory(entityManager, workstation, local7) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		if (boolean != False)

		    if (local7 > 0)

		        [instruction error - managed method being called is null]

		        if (local7 != 0)
		        endif
                
		        local7 += 24

		        if (local7 == 0)
		        endif
                
		        ulong local15 = 0
		        ulong local16 = 0

		        System.Boolean boolean2 = .HasComponent<ProjectM.InventoryBuffer>(inventoryOwner) //(Entity entity)

		        if (boolean2 != False)
                    goto INSN_1818B24AE
                endif

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.InventoryOwner>()

		        if (boolean3 == False)
                    goto INSN_1818B2549
                endif

		        Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		        System.Boolean boolean4 = .HasComponent<ProjectM.InventoryBuffer>(syncedEntityOrNull) //(Entity entity)

		        if (boolean4 == False)
                    goto INSN_1818B2549
                endif

		        INSN_1818B24AE:

		        System.Boolean boolean5 = EntityManagerExtensions.TryGetBuffer<ProjectM.InventoryBuffer>(entityManager, inventoryOwner, local15) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		        if (boolean5 == False)
                    goto INSN_1818B2549
                endif

		        Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray(local15) //(Allocator allocator)

		        if (nativeArray <= 0)
                    goto INSN_1818B2549
                endif
		        System.Void* local26 = nativeArray.m_Buffer

		        [instruction error - managed method being called is null]

		        if (nativeArray == 0)
                    goto INSN_1818B253F
                endif

		        INSN_1818B253F:

		        if (nativeArray != 0)
                    goto INSN_1818B2510
                endif

		        INSN_1818B2549:

		        System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equipment>()

		        if (boolean6 == False)
                    goto INSN_1818B259E
                endif

		        System.Boolean isEquipped = .IsEquipped()

		        if (isEquipped == False)
                    goto INSN_1818B259E
                endif
		        local10 += 1

		        INSN_1818B259E:
		        isEquipped.m_value = local10
		        System.Boolean local31 = local10 <= 
		        return local31



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean HasItemInInventory2(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity workstation, Unity.Entities.Entity inventoryOwner, ProjectM.PrefabGUID type, System.Int32 stacks)
		ulong local5 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.HasItemInInventory2()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean HasFreeStackSpaceOfType(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity inventoryOwner, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap, ProjectM.PrefabGUID itemType, System.Int32 stacks)
		System.Int32 local5 = itemType.GuidHash
		ulong local6 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory()

		if (boolean != False)
		    ulong local9 = 0

		    System.Boolean boolean2 = .HasComponent<ProjectM.Restricted_InventoryBuffer>(inventoryOwner) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.Restricted_InventoryBuffer> buffer = .GetBuffer<ProjectM.Restricted_InventoryBuffer>(inventoryOwner) //(Entity entity)
		    endif
            

		    System.Boolean boolean3 = itemDataMap.TryGetValue()

		    if (boolean3 == False)
                goto INSN_1818B22B0
            endif
		    ulong local14 = 0
		    ulong local15 = 0

		    if ( <= local15)
                goto INSN_1818B22B0
            endif

		    if (boolean3 <= False)
                goto INSN_1818B21A3
            endif

		    INSN_1818B21A3:
		    ulong local16 = 0

		    [instruction error - managed method being called is null]

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty != False)
                goto INSN_1818B222A
            endif

		    System.Int32 length = .Length

		    T item = .Item

		    T item2 = .Item

		    INSN_1818B222A:
		    ulong local23 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (item2 == 0)
                goto INSN_1818B2281
            endif
		    ulong local25 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (item2 != 0)
                goto INSN_1818B2271
            endif

		    [instruction error - managed method being called is null]

		    if (item2 == 0)
                goto INSN_1818B2281
            endif

		    INSN_1818B2271:

		    if (item2 == 0)
                goto INSN_1818B2295
            endif

		    if ( != item2)
                goto INSN_1818B2295
            endif

		    INSN_1818B2281:

		    [instruction error - managed method being called is null]

		    if (item2 == 0)
                goto INSN_1818B2298
            endif

		    INSN_1818B2295:
		    local14 += local6

		    INSN_1818B2298:
		    local15 += 1
		    local6 += 24
		endif
        
		ulong local29 = 0
		return local29



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean HasFreeStackSpaceForItems(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity inventoryEntity, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap, Unity.Collections.NativeArray`1<ProjectM.RecipeOutputBuffer> items)
		ulong local4 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent<ProjectM.Restricted_InventoryBuffer>(inventoryEntity) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.Restricted_InventoryBuffer> buffer = .GetBuffer<ProjectM.Restricted_InventoryBuffer>(inventoryEntity) //(Entity entity)
		    endif
            
		    System.Int64 local10 = 1
		    System.UInt32 local12 = local10 + 1

		    ..ctor()
		    ulong local13 = 0

		    if (local4 <= 0)
                goto INSN_1818B1E4C
            endif

		    if (.ctor <= 0)
                goto INSN_1818B1CF5
            endif

		    INSN_1818B1CF5:
		    System.Int64 local14 = 0xFFFFFFFF

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty != False)
                goto INSN_1818B1D88
            endif

		    System.Int32 length = .Length

		    T item = .Item

		    T item2 = .Item

		    INSN_1818B1D88:
		    local4 -= local4

		    [instruction error - managed method being called is null]

		    if (local4 != 0)
                goto INSN_1818B1DF8
            endif

		    TValue item3 = local4.Item
		      = .

		    INSN_1818B1DF8:
		    local13 += 1
		    local4 += 24
		    local4.m_value = local4

		    INSN_1818B1E4C:
		      = local14.

		    if (local4 <= 0)
                goto INSN_1818B1FD2
            endif
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local25 = 0

		    if ( <= local25)
                goto INSN_1818B1FB2
            endif
		    ulong local26 = 0
		    ulong local27 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (local4 == 0)
                goto INSN_1818B1EED
            endif
		    ulong local29 = 0

		    [instruction error - managed method being called is null]

		    if (local4 != 0)
                goto INSN_1818B1F93
            endif

		    INSN_1818B1EED:

		    System.Boolean boolean3 = itemDataMap.TryGetValue(local4, local29) //(TKey key, TValue& item)

		    if (boolean3 == False)
                goto INSN_1818B1F93
            endif

		    if (constant40 == 0)
                goto INSN_1818B1F1B
            endif

		    INSN_1818B1F1B:

		    if (local4 <= 0)
                goto INSN_1818B1FA5
            endif

		    ProjectM.ItemData item4 = itemDataMap.Item
		    System.Int32 maxStacks = item4.MaxStacks
		    maxStacks -= maxStacks

		    if (maxStacks <= 0)
                goto INSN_1818B1F93
            endif
		    local4 -= local4
		    local26.m_value = local4

		    INSN_1818B1F93:
		    local25 += 1
		    local26 += 24

		    INSN_1818B1FA5:

		    INSN_1818B1FB2:
		    local4 += 1
		    maxStacks += 8

		    INSN_1818B1FD2:
		else
		    ulong local34 = 0
		endif
        
		return local34



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Int32 GetFreeStacksOfType(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity inventoryOwner, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap, ProjectM.PrefabGUID itemType)
		System.Int32 local4 = itemType.GuidHash
		ulong local5 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory()

		if (boolean != False)
		    ulong local8 = 0

		    System.Boolean boolean2 = .HasComponent<ProjectM.Restricted_InventoryBuffer>(inventoryOwner) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.Restricted_InventoryBuffer> buffer = .GetBuffer<ProjectM.Restricted_InventoryBuffer>(inventoryOwner) //(Entity entity)
		    endif
            
		    ulong local12 = 0

		    System.Boolean boolean3 = itemDataMap.TryGetValue()

		    if (boolean3 == False)
                goto INSN_1818B116F
            endif
		    ulong local14 = 0

		    if ( <= local12)
                goto INSN_1818B1162
            endif

		    if (boolean3 <= False)
                goto INSN_1818B1023
            endif

		    INSN_1818B1023:

		    ProjectM.ItemData item = itemDataMap.Item
		    System.Int32 maxStacks = item.MaxStacks
		    ulong local18 = 0

		    [instruction error - managed method being called is null]
		    Unity.Entities.Entity local19 = item.Entity

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty != False)
                goto INSN_1818B10C6
            endif

		    System.Int32 length = .Length

		    T item2 = .Item

		    T item3 = .Item

		    INSN_1818B10C6:
		    ulong local26 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (item3 == 0)
                goto INSN_1818B1120
            endif
		    ulong local28 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (item3 != 0)
                goto INSN_1818B110E
            endif

		    [instruction error - managed method being called is null]

		    if (item3 == 0)
                goto INSN_1818B1120
            endif

		    INSN_1818B110E:

		    if (item3 == 0)
                goto INSN_1818B1136
            endif

		    INSN_1818B1120:

		    [instruction error - managed method being called is null]

		    if (item3 == 0)
                goto INSN_1818B1139
            endif

		    INSN_1818B1136:
		    local12 += maxStacks

		    INSN_1818B1139:
		    local14 += 1
		    local5 += 24

		    INSN_1818B1162:
		else
		    ulong local32 = 0
		endif
        
		return local32



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean WorkstationHasRecipe(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity targetWorkStation, ProjectM.PrefabGUID itemGuid, ProjectM.GameDataSystem gameDataSystem, Unity.Entities.BufferFromEntity`1<ProjectM.RecipeOutputBuffer> getOutputItems, System.Nullable`1<ProjectM.RecipeData>& recipe)
		System.Int32 local6 = itemGuid.GuidHash

		Unity.Entities.DynamicBuffer`1<ProjectM.WorkstationRecipesBuffer> buffer = .GetBuffer<ProjectM.WorkstationRecipesBuffer>(targetWorkStation) //(Entity entity)
		ulong local9 = 0

		System.Int32 length = .Length

		if (length > 0)

		    ProjectM.WorkstationRecipesBuffer item = .Item
		    ProjectM.PrefabGUID local13 = item.RecipeGuid

		    System.Boolean boolean = .TryGetValue()

		    if (boolean != False)

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		        System.Int32 length2 = .Length

		        if (length2 > 0)
		            ulong local17 = 0

		            ProjectM.RecipeOutputBuffer item3 = .Item
		            ProjectM.PrefabGUID local20 = item3.Guid

		            [instruction error - managed method being called is null]

		            if (item3 != 0)
                        goto INSN_1818B482F
                    endif
		        endif
                
		        local9 += 1

		        System.Int32 length3 = .Length
		    endif
            
		    ulong local22 = 0
		    length.m_value = local22
		    length. = local22
		    length. = local22
		    length. = local22
		    ulong local23 = 0
		    return local23

		    INSN_1818B482F:
		    ulong local24 = 0

		    local22..ctor()
		    local22.m_value = constant14
		    local22. = local24
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean WorkstationHasRecipeWithoutFromEntity(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity targetWorkStation, ProjectM.PrefabGUID itemGuid, ProjectM.GameDataSystem gameDataSystem, System.Nullable`1<ProjectM.RecipeData>& recipe)
		System.Int32 local5 = itemGuid.GuidHash

		Unity.Entities.DynamicBuffer`1<ProjectM.WorkstationRecipesBuffer> buffer = .GetBuffer<ProjectM.WorkstationRecipesBuffer>(targetWorkStation) //(Entity entity)
		ulong local8 = 0

		System.Int32 length = .Length

		if (length > 0)

		    ProjectM.WorkstationRecipesBuffer item = .Item
		    ProjectM.PrefabGUID local12 = item.RecipeGuid

		    System.Boolean boolean = .TryGetValue()

		    if (boolean != False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.RecipeOutputBuffer> buffer2 = .GetBuffer<ProjectM.RecipeOutputBuffer>()

		        System.Int32 length2 = .Length

		        if (length2 > 0)
		            ulong local16 = 0

		            ProjectM.RecipeOutputBuffer item2 = .Item
		            ProjectM.PrefabGUID local19 = item2.Guid

		            [instruction error - managed method being called is null]

		            if (item2 != 0)
                        goto INSN_1818B45EE
                    endif
		        endif
                
		        local8 += 1

		        System.Int32 length3 = .Length
		    endif
            
		    ulong local21 = 0
		    length.m_value = local21
		    length. = local21
		    length. = local21
		    length. = local21
		    ulong local22 = 0
		    return local22

		    INSN_1818B45EE:
		    ulong local23 = 0

		    local21..ctor()
		    local21.m_value = constant14
		    local21. = local23
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean CanCraftRecipe(Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> recipeHashLookupMap, Unity.Entities.EntityManager entityManager, Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer> inventory, ProjectM.PrefabGUID recipeGuid, System.Single resourceMultiplier)
		ulong local5 = 0

		[instruction error - managed method being called is null]

		if (local5 == 0)

		    TValue item = .Item

		    Unity.Entities.DynamicBuffer`1<ProjectM.RecipeRequirementBuffer> buffer = .GetBuffer<ProjectM.RecipeRequirementBuffer>()
		    ulong local10 = 0

		    System.Int32 length = .Length

		    if (length > 0)

		        ProjectM.RecipeRequirementBuffer item2 = .Item
		        ulong local16 = 0

		        if (constant22 > 0)
		            ProjectM.PrefabGUID local18 = item2.Guid

		            [instruction error - managed method being called is null]

		            if (Math != 0)
		            endif
                    

		            if (Math == 0)
		            endif
                    
		            local10 += 1

		            System.Int32 length2 = .Length
		        endif
                
		        System.Int64 local20 = 1
		        return local20
		    endif
            
		    ulong local22 = 0
		    return local22



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static ProjectM.PrefabGUID GetMatchingRecipe(Unity.Entities.EntityManager entityManager, Unity.Entities.DynamicBuffer`1<ProjectM.RefinementstationRecipesBuffer> recipies, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> recipeHashLookupMap, Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer> inventory, System.Single resourceMultiplier, System.Nullable`1<ProjectM.StationServants> servants, System.Boolean debugProgression, System.Boolean skipItemRequirement)
		. = 18446744073709551614
		ulong local8 = 0

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    ProjectM.RefinementstationRecipesBuffer current = .Current

		    if (constant10 == 0)

		        if (current != 0)
		            ProjectM.PrefabGUID local15 = current.RecipeGuid

		            System.Boolean boolean2 = ProjectM.InventoryUtilities.CanCraftRecipe()

		            if (boolean2 != False)
		                ProjectM.PrefabGUID local17 = current.RecipeGuid
		                local8 += 1
		            else
		                ProjectM.PrefabGUID local19 = current.RecipeGuid
		                local8 += 1
		            else
		                local8 += 1
		                ulong local22 = 0
		            endif
                    

		            .Dispose()

		            if (constant24 != 0)
                        goto INSN_1818B18F7
                    endif

		            if (local8 == 0)
                        goto INSN_1818B18D2
                    endif
		            System.Int32 -1 = 4294967295

		            if ( == 104)
                        goto INSN_1818B18D5
                    endif

		            INSN_1818B18D2:

		            INSN_1818B18D5:
		            return local22

		            INSN_1818B18F7:



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean HasItemInInventory(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target, ProjectM.PrefabGUID type, System.Int32 stacks, System.Int32& amount)
		ulong local5 = 0
		System.Int32 local6 = type.GuidHash

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory(entityManager, target, local5) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)
		ulong local9 = 0

		if (boolean != False)

		    if (local5 > 0)

		        [instruction error - managed method being called is null]

		        if (local5 != 0)
		        endif
                
		        local5 += 24

		        if (local5 == 0)
		        endif
                
		        System.Boolean local11 = local9 <= stacks
		        return local11
		    endif
            
		    ulong local12 = 0
		    return local12



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean HasItemInInventory(Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer> inventory, ProjectM.PrefabGUID type, System.Int32 stacks, System.Int32& amount)
		System.Int32 m_Length = inventory.m_Length
		ulong local5 = 0
		System.Int32 local6 = type.GuidHash

		if (m_Length > 0)
		    //UNKNOWN CLASS OFFSET READ HERE

		    [instruction error - managed method being called is null]

		    if ( != 0)
		    endif
            
		     += 24

		    if ( == 0)
		    endif
            
		    System.Boolean local8 = local5 <= stacks
		    amount.m_value = local5
		    return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean HasItemInInventory(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target, ProjectM.PrefabGUID type, System.Int32 stacks)
		ulong local4 = 0
		System.Int32 local5 = type.GuidHash

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory(entityManager, target, local4) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		if (boolean != False)
		    ulong local8 = 0

		    if (local4 > 0)

		        [instruction error - managed method being called is null]

		        if (local4 != 0)
		        endif
                
		        local4 += 24

		        if (local4 == 0)
		        endif
                
		        System.Boolean local10 = local8 <= stacks
		        return local10
		    endif
            
		    ulong local11 = 0
		    return local11



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean HasItemInInventory(Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer> inventory, ProjectM.PrefabGUID type, System.Int32 stacks)
		ulong local3 = 0
		System.Int32 local4 = type.GuidHash

		if ( > 0)

		    [instruction error - managed method being called is null]

		    if ( != 0)
		    endif
            

		    if ( == 0)
		    endif
            
		    System.Boolean local7 = local3 <= stacks
		    return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean HasItemInInventory(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target, Unity.Entities.Entity itemEntity, System.Int32 stacks)
		ulong local4 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory(entityManager, target, local4) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		if (boolean != False)
		    ulong local7 = 0

		    if (local4 > 0)

		        Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		        System.Boolean boolean2 = Unity.Entities.Entity.op_Inequality(syncedEntityOrNull, itemEntity) //(Entity lhs, Entity rhs)

		        if (boolean2 == False)

		            if ( >= stacks)
                        goto INSN_1818B280B
                    endif
		        endif
                
		        local7 += 1
		        local4 += 24
		    endif
            
		    ulong local13 = 0
		    return local13

		    INSN_1818B280B:
		endif
        
		ulong local15 = 0
		return local15



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean HasItemInInventory(Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer> inventory, Unity.Entities.Entity itemEntity, System.Int32 stacks)
		System.Int32 m_Length = inventory.m_Length

		if (m_Length > 0)
		    ulong local5 = 0
		    //UNKNOWN CLASS OFFSET READ HERE

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull == 0)

		        if ( >= stacks)
                    goto INSN_1818B28CC
                endif
		    endif
            
		    local5 += 1
		     += 24
		endif
        
		ulong local9 = 0
		return local9

		INSN_1818B28CC:



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean HasItemInInventory(Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer> inventory, ProjectM.PrefabGUID type, System.Int32 stacks, System.Int32 slotIndex)

		if (slotIndex < )
		    ulong local5 = 0
		    //UNKNOWN CLASS OFFSET READ HERE

		    [instruction error - managed method being called is null]

		    if (constant2 != 0)
		    endif
            
		    System.Boolean local6 = local5 <= stacks
		    return local6
		endif
        
		ulong local7 = 0
		return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean HasItemInInventory(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target, Unity.Entities.Entity itemEntity)
		ulong local3 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory(entityManager, target, local3) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		if (boolean != False)
		    ulong local6 = 0
		    ulong local7 = 0

		    if (local3 > 0)

		        Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		        System.Boolean boolean2 = Unity.Entities.Entity.op_Equality(syncedEntityOrNull, itemEntity) //(Entity lhs, Entity rhs)

		        if (boolean2 != False)
                    goto INSN_1818B26A2
                endif
		        local7 += 1
		        local3 += 24
		    endif
            
		    ulong local13 = 0
		    return local13

		    INSN_1818B26A2:
		endif
        
		ulong local15 = 0
		return local15



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean HasItemInInventory(Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>& inventory, Unity.Entities.Entity itemEntity)
		ulong local2 = 0
		ulong local3 = 0

		if (local2 > 0)

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		    System.Boolean boolean = Unity.Entities.Entity.op_Equality(syncedEntityOrNull, itemEntity) //(Entity lhs, Entity rhs)

		    if (boolean != False)
                goto INSN_1818B2975
            endif
		    local3 += 1
		    local3 += 24
		endif
        
		ulong local9 = 0
		return local9

		INSN_1818B2975:



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean HasItemOfCategory(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap, Unity.Entities.Entity target, ProjectM.ItemCategory itemCategory)
		ulong local4 = 0
		ulong local7 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory(entityManager, target, local4) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		if (boolean != False)

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equipment>(entityManager, target, local4) //(EntityManager entityManager, Entity entity, T& component)
		    ulong local11 = 0

		    if (boolean2 != False)
		        System.Int32 2 = 2

		        ..ctor(2) //(Allocator allocator)

		        .GetAllEquipmentEntities()

		        System.Int32 length = .Length

		        if (length > 0)

		            Unity.Entities.Entity item = .Item

		            System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.ItemData>(entityManager, item, local7) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean3 != False)

		                if ( == itemCategory)
		                endif
                        
		                local11 += 1

		                System.Int32 length2 = .Length
		            endif
                    

		            if (local4 > 0)

		                System.Boolean boolean4 = itemDataMap.TryGetValue()

		                if (boolean4 != False)
		                endif
                        
		                local11 += 1
		                local4 += 24
		            endif
                    
		            ulong local18 = 0
		            return local18
		        endif
                



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean HasItemOfCategory(Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer> inventory, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap, ProjectM.ItemCategory itemCategory)
		ulong local3 = 0
		System.Int32 m_Length = inventory.m_Length

		if (m_Length > 0)
		    ulong local5 = 0
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Boolean boolean = itemDataMap.TryGetValue()

		    if (boolean != False)

		        if ( == itemCategory)
		        endif
                
		        local5 += 1
		         += 24
		    endif
            
		    ulong local7 = 0
		    return local7
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Int32 ItemOfCategoryCount(Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer> inventory, ProjectM.ItemCategory itemCategory, Unity.Entities.ComponentDataFromEntity`1<ProjectM.ItemData> getItemData)
		System.Int32 m_Length = inventory.m_Length
		ulong local5 = 0

		if (m_Length > 0)
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local6 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if ( == 0)

		        Unity.Entities.Entity item = prefabLookupMap.Item

		        System.Boolean boolean = getItemData.HasComponent(item) //(Entity entity)

		        if (boolean != False)

		            T item2 = .Item

		            if ( != itemCategory)

		                if ( < itemCategory)
		                      =  * .
		                endif
                        
		            endif
                    
		             += 24

		            if ( == itemCategory)
		            endif
                    

		            System.Int32 int32 = UnityEngine.Mathf.CeilToInt(local5) //(Single f)
		            return int32



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean HasEmptySlots(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap, Unity.Entities.Entity inventoryOwner, ProjectM.PrefabGUID itemType)
		System.Int32 local4 = itemType.GuidHash

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent<ProjectM.Restricted_InventoryBuffer>(inventoryOwner) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.Restricted_InventoryBuffer> buffer = .GetBuffer<ProjectM.Restricted_InventoryBuffer>(inventoryOwner) //(Entity entity)
		    endif
            

		    System.Boolean boolean3 = itemDataMap.TryGetValue()

		    if (boolean3 == False)
                goto INSN_1818B1B00
            endif
		    ulong local12 = 0

		    if ( <= 0)
                goto INSN_1818B1B00
            endif

		    System.Boolean isEmpty = itemDataMap.IsEmpty

		    if (isEmpty != False)
                goto INSN_1818B1AA8
            endif

		    System.Int32 length = itemDataMap.Length

		    T item = itemDataMap.Item

		    INSN_1818B1AA8:
		    ulong local17 = 0

		    [instruction error - managed method being called is null]
		    System.Int32 local19 = inventoryOwner.Index

		    [instruction error - managed method being called is null]

		    if (item == 0)
                goto INSN_1818B1AF1
            endif

		    System.Boolean isEmpty2 = local19.IsEmpty

		    if (isEmpty2 != False)
                goto INSN_1818B1B25
            endif

		    [instruction error - managed method being called is null]

		    if (isEmpty2 != False)
                goto INSN_1818B1B25
            endif

		    INSN_1818B1AF1:
		    local12 += 1
		     += 24
		endif
        
		ulong local23 = 0
		return local23

		INSN_1818B1B25:



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Int32 GetFreeSlotsCount(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity inventoryOwner)

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory()

		if (boolean != False)
		    ulong local6 = 0

		    System.Boolean boolean2 = .HasComponent<ProjectM.Restricted_InventoryBuffer>(inventoryOwner) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.Restricted_InventoryBuffer> buffer = .GetBuffer<ProjectM.Restricted_InventoryBuffer>(inventoryOwner) //(Entity entity)
		    endif
            

		    if ( <= 0)
                goto INSN_1818B0E4F
            endif

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty != False)
                goto INSN_1818B0E07
            endif

		    System.Int32 length = .Length

		    T item = .Item

		    INSN_1818B0E07:
		    ulong local13 = 0

		    [instruction error - managed method being called is null]
		    System.Int32 local15 = inventoryOwner.Index

		    [instruction error - managed method being called is null]

		    if (item == 0)
                goto INSN_1818B0E38
            endif

		    System.Boolean isEmpty2 = local15.IsEmpty

		    if (isEmpty2 == False)
                goto INSN_1818B0E38
            endif
		    local6 += 1

		    INSN_1818B0E38:
		    local6 += 1
		     += 24

		    INSN_1818B0E4F:
		    return local6
		endif
        
		ulong local18 = 0
		return local18



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean TryGetItemAtSlot(Unity.Entities.DynamicBuffer`1<ProjectM.InventoryBuffer> inventory, System.Int32 slotIndex, ProjectM.InventoryBuffer& item)

		System.Int32 length = inventory.Length

		if (slotIndex < length)

		    T item = .Item
		    ulong local5 = 0
		    item.ItemEntity = constant9
		    ProjectM.PrefabGUID itemType = item.ItemType

		    [instruction error - managed method being called is null]
		    System.Int32 local8 = itemType.GuidHash

		    [instruction error - managed method being called is null]

		    if (item == 0)
		        return True
		    endif
            
		    ulong local9 = 0
		    item.ItemEntity = local9
		    item. = local9
		    item.Stacks = local9
		    return local9



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean TryGetItemAtSlot(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity inventoryOwner, System.Int32 slotIndex, ProjectM.InventoryBuffer& item)
		ulong local4 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory(entityManager, inventoryOwner, local4) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		if (boolean != False)

		    if (slotIndex < )
		        ulong local7 = 0
		        item.ItemEntity = 
		        ProjectM.PrefabGUID itemType = item.ItemType

		        [instruction error - managed method being called is null]
		        System.Int32 local10 = itemType.GuidHash

		        [instruction error - managed method being called is null]

		        if (local4 == 0)
		            return True
		        endif
                
		        ulong local11 = 0
		        item.ItemEntity = local11
		        item. = local11
		        item.Stacks = local11
		        return local11



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean TryGetItemAtSlot(Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer> inventory, System.Int32 slotIndex, ProjectM.InventoryBuffer& item)

		if (slotIndex < )
		    ulong local3 = 0
		    //UNKNOWN CLASS OFFSET READ HERE
		    item.ItemEntity = 
		    ProjectM.PrefabGUID itemType = item.ItemType

		    [instruction error - managed method being called is null]
		    System.Int32 local6 = itemType.GuidHash

		    [instruction error - managed method being called is null]

		    if (constant2 == 0)
		        return True
		    endif
            
		    ulong local7 = 0
		    item.ItemEntity = local7
		    item. = local7
		    item.Stacks = local7
		    return local7
		endif
        
		ulong local8 = 0
		item.ItemEntity = local8
		item. = local8
		item.Stacks = local8
		return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Int32 GetItemSlot(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity inventoryOwner, ProjectM.PrefabGUID itemType, Unity.Entities.Entity itemEntity)
		ulong local4 = 0
		System.Int32 local5 = itemType.GuidHash

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory(entityManager, inventoryOwner, local4) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		if (boolean != False)
		    ulong local8 = 0

		    if (local4 > 0)

		        Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		        System.Boolean boolean2 = Unity.Entities.Entity.op_Inequality(syncedEntityOrNull, itemEntity) //(Entity lhs, Entity rhs)

		        if (boolean2 == False)

		            [instruction error - managed method being called is null]

		            if (boolean2 != False)
                        goto INSN_1818B1442
                    endif
		        endif
                
		        local8 += 1
		        local4 += 24
		    endif
            
		    System.Int64 local15 = 0xFFFFFFFF

		    INSN_1818B1442:
		    return local15
		endif
        
		ulong local16 = 0
		return local16



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Int32 GetItemSlot(Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer> inventory, ProjectM.PrefabGUID itemType, Unity.Entities.Entity itemEntity)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 local5 = itemType.GuidHash
		System.Int32 m_Length = inventory.m_Length

		if (m_Length > 0)
		    //UNKNOWN CLASS OFFSET READ HERE

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull == 0)
		        //UNKNOWN CLASS OFFSET READ HERE

		        [instruction error - managed method being called is null]

		        if (syncedEntityOrNull != 0)
                    goto INSN_1818B15F0
                endif
		    endif
            
		    local4 += 1
		    local4 += 1
		     += 24
		endif
        
		System.Int64 local11 = 0xFFFFFFFF
		return local11

		INSN_1818B15F0:



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Int32 GetItemSlot(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity inventoryOwner, ProjectM.PrefabGUID itemType)
		ulong local3 = 0
		System.Int32 local4 = itemType.GuidHash

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory(entityManager, inventoryOwner, local3) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		if (boolean != False)
		    ulong local7 = 0

		    if (local3 > 0)

		        Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		        [instruction error - managed method being called is null]

		        if (syncedEntityOrNull != 0)
                    goto INSN_1818B169D
                endif
		        local7 += 1
		        local3 += 24
		    endif
            
		    System.Int64 local12 = 0xFFFFFFFF

		    INSN_1818B169D:
		    return local12
		endif
        
		System.Int64 local13 = 0xFFFFFFFF
		return local13



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Int32 GetItemSlot(Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer> inventory, ProjectM.PrefabGUID itemType)
		ulong local3 = 0
		System.Int32 local4 = itemType.GuidHash
		System.Int32 m_Length = inventory.m_Length

		if (m_Length > 0)
		    //UNKNOWN CLASS OFFSET READ HERE

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		    //UNKNOWN CLASS OFFSET READ HERE

		    [instruction error - managed method being called is null]

		    if (syncedEntityOrNull != 0)
                goto INSN_1818B151C
            endif
		    local3 += 1
		    local3 += 1
		     += 24
		endif
        
		System.Int64 local9 = 0xFFFFFFFF
		return local9

		INSN_1818B151C:



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean TryGetItemSlot(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity inventoryOwner, ProjectM.PrefabGUID itemType, System.Int32& slotId)
		ulong local4 = 0
		System.Int32 local5 = itemType.GuidHash

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory(entityManager, inventoryOwner, local4) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		if (boolean != False)
		    ulong local8 = 0

		    if (local4 > 0)

		        [instruction error - managed method being called is null]

		        if (boolean != False)
                    goto INSN_1818B43F6
                endif
		        local8 += 1
		        local4 += 24
		    endif
            
		    ulong local10 = 0
		    return local10

		    INSN_1818B43F6:
		    slotId.m_value = 0
		endif
        
		ulong local12 = 0
		return local12



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean TryGetItemSlot(Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer> inventory, ProjectM.PrefabGUID itemType, System.Int32& slotId)
		System.Int32 m_Length = inventory.m_Length
		ulong local4 = 0
		System.Int32 local5 = itemType.GuidHash

		if (m_Length > 0)
		    //UNKNOWN CLASS OFFSET READ HERE

		    [instruction error - managed method being called is null]

		    if (m_Length != 0)
                goto INSN_1818B4348
            endif
		    local4 += 1
		    local4 += 1
		     += 24
		endif
        
		ulong local7 = 0
		return local7

		INSN_1818B4348:
		slotId.m_value = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Int32 ItemCount(Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer>& inventory, ProjectM.PrefabGUID type)
		ulong local2 = 0
		System.Int32 local3 = type.GuidHash

		if ( > 0)

		    [instruction error - managed method being called is null]

		    if (constant3 != 0)
		    endif
            
		    local2 += 1
		    local2 += 24
		endif
        
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Int32 ItemCount(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity inventoryTarget, ProjectM.PrefabGUID type)
		ulong local3 = 0
		System.Int32 local4 = type.GuidHash

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory(entityManager, inventoryTarget, local3) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		if (boolean != False)
		    ulong local7 = 0

		    if (local3 > 0)

		        [instruction error - managed method being called is null]

		        if (local3 != 0)
		        endif
                
		        local3 += 24

		        if (local3 == 0)
		        endif
                
		        return local7
		    endif
            
		    ulong local9 = 0
		    return local9



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean IsInventoryEmpty(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity inventoryTarget)
		ulong local2 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory(entityManager, inventoryTarget, local2) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		if (boolean != False)

		    System.Boolean isInventoryEmpty = ProjectM.InventoryUtilities.IsInventoryEmpty(local2) //(NativeArray`1 inventory)
		    return isInventoryEmpty
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean IsInventoryEmpty(Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer> inventory)
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    T current = .Current
		    ulong local7 = 0

		    [instruction error - managed method being called is null]
		    System.Void* local9 = inventory.m_Buffer

		    [instruction error - managed method being called is null]

		    if (current != 0)
		        ulong local10 = 0
		        local2 += 1
		    else
		        local2 += 1
		    endif
            

		    .Dispose()

		    if (constant18 != 0)
                goto INSN_1818B311D
            endif

		    if (local2 == 0)
                goto INSN_1818B3109
            endif
		    System.Int32 -1 = 4294967295

		    if ( == 65)
                goto INSN_1818B310B
            endif

		    INSN_1818B3109:

		    INSN_1818B310B:
		    return True

		    INSN_1818B311D:



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean IsInventoryFull(Unity.Collections.NativeArray`1<ProjectM.InventoryBuffer> inventory)
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    T current = .Current
		    ulong local7 = 0

		    [instruction error - managed method being called is null]
		    System.Void* local9 = inventory.m_Buffer

		    [instruction error - managed method being called is null]

		    if (current != 0)
		        ulong local10 = 0
		        local2 += 1
		    else
		        local2 += 1
		    endif
            

		    .Dispose()

		    if (constant18 != 0)
                goto INSN_1818B32FD
            endif

		    if (local2 == 0)
                goto INSN_1818B32E9
            endif
		    System.Int32 -1 = 4294967295

		    if ( == 65)
                goto INSN_1818B32EB
            endif

		    INSN_1818B32E9:

		    INSN_1818B32EB:
		    return True

		    INSN_1818B32FD:



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Boolean IsInventoryFull(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity inventoryTarget)
		ulong local2 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory(entityManager, inventoryTarget, local2) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)

		if (boolean != False)

		    System.Boolean isInventoryFull = ProjectM.InventoryUtilities.IsInventoryFull(local2) //(NativeArray`1 inventory)
		    return isInventoryFull
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static ProjectM.ItemData GetItemDataFromType(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemLookup, ProjectM.PrefabGUID itemType)
		ulong local3 = 0

		System.Boolean boolean = itemType.TryGetValue()

		if (boolean != False)
		    ulong local5 = 0
		endif
        
		entityManager.m_EntityDataAccess = local3
		entityManager. = local3
		entityManager. = local3
		return entityManager



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilities
	static System.Int32 GetItemSlots(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity inventoryTarget)
		ulong local2 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory(entityManager, inventoryTarget, local2) //(EntityManager entityManager, Entity entity, NativeArray`1& inventory)
		ulong local5 = 0
		return local5


