Type: InventoryUtilitiesServer


	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Boolean TryGetInventoryBuffer(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.InventoryBuffer>& inventory)

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventoryEntity()

		if (boolean == False)
		    ulong local6 = 0
		    inventory.m_Buffer = local6
		    inventory. = local6
		    return local6
		endif
        

		System.Boolean boolean2 = EntityManagerExtensions.TryGetBuffer<ProjectM.InventoryBuffer>()
		return boolean2



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Boolean TryGetInventoryBuffer(Unity.Entities.BufferFromEntity`1<ProjectM.InventoryBuffer> getInventoryBuffer, Unity.Entities.ComponentDataFromEntity`1<ProjectM.InventoryOwner> getInventoryOwner, Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.InventoryBuffer>& inventory)
		Unity.Entities.LookupCache m_Cache = getInventoryOwner.m_Cache
		  = getInventoryBuffer.
		ulong local7 = 0

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean == False)

		    System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_1833D3C58
            endif

		    T item = .Item
		      = .

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		    System.Boolean boolean3 = .HasComponent(syncedEntityOrNull) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_1833D3C58
            endif
		endif
        

		System.Boolean boolean4 = getInventoryBuffer.HasComponent(entity) //(Entity entity)

		if (boolean4 != False)
            goto INSN_1833D3C63
        endif

		INSN_1833D3C58:
		ulong local16 = 0
		inventory.m_Buffer = local16
		inventory. = local16

		INSN_1833D3C63:

		Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		inventory.m_Buffer = constant30
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Boolean TryGetInventoryBuffer(Unity.Entities.BufferFromEntity`1<ProjectM.InventoryBuffer> getInventoryBuffer, ProjectM.InventoryOwner inventoryOwner, Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.InventoryBuffer>& inventory)
		System.Int32 version = inventoryOwner.ExternalInventoryEntity._Entity.Version
		  = getInventoryBuffer.

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		    System.Boolean boolean2 = .HasComponent(syncedEntityOrNull) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_1833D3E25
            endif
		endif
        

		System.Boolean boolean3 = getInventoryBuffer.HasComponent(entity) //(Entity entity)

		if (boolean3 != False)
            goto INSN_1833D3E30
        endif

		INSN_1833D3E25:
		ulong local12 = 0
		inventory.m_Buffer = local12
		inventory. = local12

		INSN_1833D3E30:

		Unity.Entities.DynamicBuffer`1<T> item = .Item
		inventory.m_Buffer = constant21
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Void InstantiateInventory(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, System.Int32 slots)
		ulong local3 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.InventoryBuffer> dynamicBuffer = .AddBuffer<ProjectM.InventoryBuffer>()

		.Clear()

		if (slots > 0)
		    ulong local6 = 0

		    System.Int32 int32 = .Add(local6) //(T elem)

		    if (slots == 0)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Boolean TryAddItem(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap, Unity.Entities.Entity target, ProjectM.PrefabGUID itemType, System.Int32 itemStacks, System.Int32& remainingStacks, Unity.Entities.Entity& newEntity, Unity.Entities.Entity previousItemEntity, System.Nullable`1<System.Int32> startIndex, System.Boolean onlyFillEmptySlots, System.Boolean onlyCheckOneSlot, System.Boolean dropRemainder)
		System.Int32 local12 = itemType.GuidHash
		ulong local13 = 0
		ulong local14 = 0
		local13.m_value = 
		local13.m_value = local14
		ulong local15 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventoryEntity(entityManager, target, target) //(EntityManager entityManager, Entity entity, Entity& inventoryEntity)

		if (boolean != False)

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetBuffer<ProjectM.InventoryBuffer>(entityManager, target, local13) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		    if (boolean2 != False)

		        System.Boolean boolean3 = entityManager.HasComponent<ProjectM.Restricted_InventoryBuffer>(target) //(Entity entity)

		        if (boolean3 != False)

		            Unity.Entities.DynamicBuffer`1<ProjectM.Restricted_InventoryBuffer> buffer = entityManager.GetBuffer<ProjectM.Restricted_InventoryBuffer>(target) //(Entity entity)
		        endif
                

		        System.Boolean boolean4 = itemDataMap.ContainsKey()

		        if (boolean4 == False)
                    goto INSN_1833D32FF
                endif

		        ProjectM.ItemData item = itemDataMap.Item
		        System.Boolean local24 = entityManager == 0xFFFFFFFFFFFFFFFF

		        if ( <= 0)
                    goto INSN_1833D3204
                endif
		        System.Int64 local27 = 0xFFFFFFFF

		        System.Int32 length = .Length
		        System.Boolean local30 = local15 <= length

		        if ( == local30)
                    goto INSN_1833D2E46
                endif

		        System.Int32 length2 = .Length
		        System.Int32 local32 = length2 - 1

		        ..ctor(local32) //(T value)

		        INSN_1833D2E46:
		        ulong local33 = 0

		        System.Int32 length3 = .Length

		        ProjectM.InventoryUtilitiesServer.Internal_TryAddItemAtSlot()
		        System.Int64 local40 = 0

		        if (local40 == 0)
                    goto INSN_1833D2F31
                endif

		        if (local27 != 0xFFFFFFFF)
                    goto INSN_1833D303A
                endif

		        INSN_1833D2F31:

		        System.Int32 value = .Value
		        length3 = value

		        System.Int32 length4 = .Length

		        if (length3 >= length4)
                    goto INSN_1833D3045
                endif
		        ulong local43 = 0

		        ProjectM.InventoryUtilitiesServer.Internal_TryAddItemAtSlot()

		        if (local12 == 0)
                    goto INSN_1833D300E
                endif

		        if (local27 != 0xFFFFFFFF)
                    goto INSN_1833D3032
                endif

		        INSN_1833D300E:
		        length3 += 1

		        System.Int32 length5 = .Length

		        INSN_1833D3032:

		        INSN_1833D303A:

		        if (local43 != 0)
                    goto INSN_1833D3049
                endif

		        INSN_1833D3045:

		        INSN_1833D3049:
		        ulong local48 = 0

		        if (local43 <= 0)
                    goto INSN_1833D31EB
                endif

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (local43 == 0)
                    goto INSN_1833D30CE
                endif

		        Unity.Entities.Entity entity = ProjectM.InventoryUtilitiesServer.CreateInventoryItemEntity()

		        INSN_1833D30CE:

		        System.Boolean boolean5 = ProjectM.InventoryUtilitiesServer.TryGetInventoryBuffer()

		        System.Boolean boolean6 = itemDataMap.HasComponent<ProjectM.Restricted_InventoryBuffer>(target) //(Entity entity)

		        if (boolean6 == False)
                    goto INSN_1833D3123
                endif

		        Unity.Entities.DynamicBuffer`1<ProjectM.Restricted_InventoryBuffer> buffer2 = itemDataMap.GetBuffer<ProjectM.Restricted_InventoryBuffer>(target) //(Entity entity)

		        INSN_1833D3123:

		        [instruction error - managed method being called is null]

		        T item2 = .Item

		        .set_Item(local27, local27) //(Int32 index, T value)
		        local43 -= local43
		        ulong local59 = 0

		        INSN_1833D31EB:

		        INSN_1833D3204:
		        local43.m_value = local43
		        local59.m_value = entity
		        ulong local60 = 0

		        if (local43 == local27)
                    goto INSN_1833D3245
                endif

		        ProjectM.InventoryUtilitiesServer.CreateInventoryChangedEvent()

		        INSN_1833D3245:

		        if (constant86 <= 0)
                    goto INSN_1833D3272
                endif

		        ProjectM.InventoryUtilitiesServer.CreateDropItem()

		        INSN_1833D3272:
		        System.Boolean local62 = constant88 != local27
		        ulong local63 = 0
		        ulong local64 = 0
		        local43.m_value = local62
		        local62.m_value = local63

		        if (constant90 <= 0)
                    goto INSN_1833D32C7
                endif

		        ProjectM.InventoryUtilitiesServer.CreateDropItem()

		        INSN_1833D32C7:

		        if (constant92 == local59)
                    goto INSN_1833D32FA
                endif
		        local59 -= constant92

		        ProjectM.InventoryUtilitiesServer.CreateInventoryChangedEvent()

		        INSN_1833D32FA:
		        System.Boolean local66 = constant92 != local59
		    else
		        ulong local67 = 0
		    endif
            
		    return local67



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Void CreateInventoryChangedEvent(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target, ProjectM.PrefabGUID itemType, System.Int32 stackDiff, ProjectM.InventoryChangedEventType changeType)
		System.Int32 local5 = itemType.GuidHash

		System.Boolean boolean = .HasComponent<ProjectM.ControlledBy>(target) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.InventoryChangedEvent>()
		    local7[0] = componentType

		    Unity.Entities.Entity entity = .CreateEntity(local7) //(ComponentType[] types)

		    .SetComponentData<ProjectM.InventoryChangedEvent>()
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Void CreateInventoryChangedEvent(EntityCommandBufferSafe commandBuffer, Unity.Entities.Entity target, ProjectM.PrefabGUID itemType, System.Int32 stackDiff, ProjectM.InventoryChangedEventType changeType)
		System.Int32 local5 = itemType.GuidHash

		Unity.Entities.Entity entity = commandBuffer.CreateEntity()

		commandBuffer.AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		[instruction error - managed method being called is null]
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Void CreateDropItem(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target, ProjectM.PrefabGUID itemType, System.Int32 stacks, Unity.Entities.Entity previousItemEntity)
		System.Int32 local5 = itemType.GuidHash

		Unity.Entities.Entity entity = .CreateEntity()

		Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		ulong local10 = 0
		  = componentData.

		System.Boolean boolean = .AddComponentData<ProjectM.DropItemAroundPosition>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Boolean TrySmartMergeInventories(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap, Unity.Entities.Entity fromInventoryEntity, Unity.Entities.Entity toInventoryEntity, System.Boolean& movedAny)
		ulong local5 = 0
		ulong local6 = 0

		[instruction error - managed method being called is null]

		if (local5 == 0)
		    ulong local7 = 0

		    System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventoryEntity(entityManager, fromInventoryEntity, local6) //(EntityManager entityManager, Entity entity, Entity& inventoryEntity)

		    if (boolean != False)

		        System.Boolean boolean2 = EntityManagerExtensions.TryGetBuffer<ProjectM.InventoryBuffer>(entityManager, fromInventoryEntity, local5) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		        if (boolean2 != False)

		            System.Boolean boolean3 = ProjectM.InventoryUtilities.TryGetInventoryEntity(entityManager, toInventoryEntity, local5) //(EntityManager entityManager, Entity entity, Entity& inventoryEntity)

		            if (boolean3 != False)

		                System.Boolean boolean4 = EntityManagerExtensions.TryGetBuffer<ProjectM.InventoryBuffer>(entityManager, toInventoryEntity, local5) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		                if (boolean4 != False)

		                    System.Int32 length = .Length

		                    if (length > 0)

		                        T item = .Item

		                        System.Boolean boolean5 = .TryGetValue(local5, local7) //(TKey key, TValue& item)

		                        if (boolean5 == False)
		                        else
		                        endif
                                

		                        System.Boolean soulBound = .SoulBound

		                        if (soulBound != False)
                                    goto INSN_1833D5F49
                                endif

		                        System.Boolean boolean6 = ProjectM.InventoryUtilitiesServer.TryGetInventoryBuffer(entityManager, toInventoryEntity, local5) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& inventory)

		                        Unity.Collections.NativeArray`1<T> nativeArray = entityManager.AsNativeArray()

		                        System.Boolean boolean7 = ProjectM.InventoryUtilities.TryGetItemAtSlot()

		                        if (boolean7 == False)
                                    goto INSN_1833D5F49
                                endif
		                        System.Int32 1 = 1

		                        System.Boolean boolean8 = ProjectM.InventoryUtilities.HasItemInInventory()

		                        if (boolean8 == False)
                                    goto INSN_1833D5F49
                                endif

		                        System.Boolean boolean9 = ProjectM.InventoryUtilitiesServer.TryMoveItem()

		                        System.Boolean boolean10 = ProjectM.InventoryUtilitiesServer.TryGetInventoryBuffer(entityManager, fromInventoryEntity, local5) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& inventory)

		                        INSN_1833D5F49:
		                        local7 += 1

		                        System.Int32 length2 = .Length
		                    endif
                            
		                else
		                    ulong local37 = 0
		                endif
                        
		                return local37



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Boolean TryMergeInventories(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap, Unity.Entities.Entity fromInventoryEntity, Unity.Entities.Entity toInventoryEntity, System.Int32& stacksTransferred)
		ulong local5 = 0
		ulong local6 = 0
		ulong local7 = 0
		local5.m_value = local6

		[instruction error - managed method being called is null]

		if (local5 == 0)

		    System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventoryEntity(entityManager, fromInventoryEntity, local7) //(EntityManager entityManager, Entity entity, Entity& inventoryEntity)

		    if (boolean != False)

		        System.Boolean boolean2 = EntityManagerExtensions.TryGetBuffer<ProjectM.InventoryBuffer>(entityManager, fromInventoryEntity, local5) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		        if (boolean2 != False)

		            System.Boolean boolean3 = ProjectM.InventoryUtilities.TryGetInventoryEntity(entityManager, toInventoryEntity, local5) //(EntityManager entityManager, Entity entity, Entity& inventoryEntity)

		            if (boolean3 != False)

		                System.Int32 length = .Length

		                if (length > 0)

		                    T item = .Item
		                    ulong local16 = 0

		                    System.Boolean boolean4 = .TryGetValue(local5, local16) //(TKey key, TValue& item)

		                    if (boolean4 == False)
		                    else
		                    endif
                            

		                    System.Boolean soulBound = .SoulBound

		                    if (soulBound != False)
                                goto INSN_1833D40DF
                            endif

		                    System.Boolean boolean5 = ProjectM.InventoryUtilitiesServer.TryMoveItem()

		                    System.Boolean boolean6 = ProjectM.InventoryUtilitiesServer.TryGetInventoryBuffer(entityManager, fromInventoryEntity, local5) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& inventory)

		                    INSN_1833D40DF:
		                    local6 += 1

		                    System.Int32 length2 = .Length
		                endif
                        
		                return True
		            endif
                    
		            ulong local27 = 0
		            return local27



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Boolean TrySortInventory(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap, Unity.Entities.Entity inventory)
		ulong local3 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventoryEntity(entityManager, inventory, inventory) //(EntityManager entityManager, Entity entity, Entity& inventoryEntity)

		if (boolean != False)

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetBuffer<ProjectM.InventoryBuffer>(entityManager, inventory, local3) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		    if (boolean2 != False)
		        ulong local7 = 0

		        System.Int32 length = .Length

		        if (length > 0)

		            T item = .Item

		            System.Boolean boolean3 = itemDataMap.TryGetValue(local3, local7) //(TKey key, TValue& item)

		            if (boolean3 != False)
		                System.Int32 1 = 1

		                System.Int32 length2 = .Length

		                if (1 < length2)

		                    T item2 = .Item
		                    ulong local13 = 0

		                    [instruction error - managed method being called is null]

		                    if (item2 != 0)
		                         -= 
		                        item2 -= item2
		                         += item2

		                        if (item2 == 0)

		                            [instruction error - managed method being called is null]

		                            if (item2 == 0)

		                                if (constant38 != 0)
		                                    ulong local16 = 0

		                                    ProjectM.InventoryUtilitiesServer.CreateInventoryChangedEvent()
		                                endif
                                        
		                                ulong local17 = 0
		                            else
		                            endif
                                    

		                            .set_Item(1, local13) //(Int32 index, T value)
		                             += 1

		                            System.Int32 length3 = .Length
		                        endif
                                

		                        .set_Item(local7, local7) //(Int32 index, T value)
		                    endif
                            
		                    local7 += 1

		                    System.Int32 length4 = .Length
		                endif
                        

		                Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		                System.Boolean boolean4 = .HasComponent<ProjectM.PlayerCharacter>(inventory) //(Entity entity)

		                if (boolean4 == False)
                            goto INSN_1833D63F7
                        endif

		                if (local3 <= 10)
                            goto INSN_1833D63F7
                        endif
		                System.Int32 -9 = 4294967287

		                Unity.Collections.NativeArray`1<T> subArray = .GetSubArray()

		                Unity.Collections.NativeSortExtension.Sort<ProjectM.InventoryBuffer, ProjectM.InventoryUtilitiesServer/InventoryBufferComparer>()
		                System.Int64 local28 = 1
		                return local28

		                INSN_1833D63F7:

		                Unity.Collections.NativeSortExtension.Sort<ProjectM.InventoryBuffer, ProjectM.InventoryUtilitiesServer/InventoryBufferComparer>()
		                System.Int64 local30 = 1
		                return local30
		            endif
                    
		            ulong local31 = 0
		            return local31



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Boolean TryMoveItem(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap, Unity.Entities.Entity fromInventoryEntity, System.Int32 fromSlotIndex, Unity.Entities.Entity toInventoryEntity, System.Boolean& movedSomeStacks, System.Int32 toSlotIndex)
		ulong local7 = 0
		ulong local8 = 0
		local7.m_value = local8

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventoryEntity(entityManager, fromInventoryEntity, fromInventoryEntity) //(EntityManager entityManager, Entity entity, Entity& inventoryEntity)

		if (boolean != False)

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetBuffer<ProjectM.InventoryBuffer>()

		    if (boolean2 != False)

		        System.Int32 length = entityManager.Length

		        if (length > fromSlotIndex)

		            System.Boolean boolean3 = ProjectM.InventoryUtilities.TryGetInventoryEntity()

		            if (boolean3 != False)

		                System.Boolean boolean4 = EntityManagerExtensions.TryGetBuffer<ProjectM.InventoryBuffer>()

		                if (boolean4 != False)

		                    System.Int32 length2 = .Length

		                    if (fromSlotIndex < length2)

		                        T item = .Item
		                        ulong local18 = 0

		                        [instruction error - managed method being called is null]

		                        [instruction error - managed method being called is null]

		                        if (item == 0)

		                            Unity.Entities.Entity syncedEntityOrNull = local18.GetSyncedEntityOrNull()

		                            if ( == 0xFFFFFFFFFFFFFFFF)

		                                local18..ctor(local8) //(T value)

		                                [instruction error - managed method being called is null]

		                                T item2 = fromInventoryEntity.Item

		                                System.Int32 length3 = fromInventoryEntity.Length

		                                if (length3 > local8)

		                                    T item3 = fromInventoryEntity.Item

		                                    System.Boolean boolean5 = fromInventoryEntity.TryGetValue()

		                                    if (boolean5 != False)

		                                        if (syncedEntityOrNull == 0)

		                                            System.Boolean soulBound = fromInventoryEntity.SoulBound

		                                            if (soulBound != False)
                                                        goto INSN_1833D4B06
                                                    endif
		                                            ulong local29 = 0

		                                            System.Boolean boolean6 = ProjectM.InventoryUtilitiesServer.TryUnequipItem()
		                                            ulong local31 = 0

		                                            [instruction error - managed method being called is null]
		                                            System.Int32 local33 = syncedEntityOrNull.Index

		                                            [instruction error - managed method being called is null]

		                                            if (boolean6 != False)

		                                                System.Boolean boolean7 = local33.TryGetSyncedEntity()

		                                                if (boolean7 != False)

		                                                    System.Boolean boolean8 = ProjectM.InventoryUtilitiesServer.TryUnequipItem()
		                                                endif
                                                        

		                                                System.Boolean boolean9 = ProjectM.InventoryUtilitiesServer.TryGetInventoryBuffer()

		                                                System.Boolean boolean10 = ProjectM.InventoryUtilitiesServer.TryGetInventoryBuffer()
		                                            endif
                                                    

		                                            [instruction error - managed method being called is null]

		                                            if (boolean5 == False)
                                                        goto INSN_1833D49DE
                                                    endif

		                                            if (boolean5 != fromInventoryEntity)
                                                        goto INSN_1833D49DE
                                                    endif

		                                            System.Boolean boolean11 = fromInventoryEntity.HasComponent<ProjectM.Restricted_InventoryBuffer>()

		                                            if (boolean11 == False)
                                                        goto INSN_1833D46FF
                                                    endif

		                                            Unity.Entities.DynamicBuffer`1<ProjectM.Restricted_InventoryBuffer> buffer = .GetBuffer<ProjectM.Restricted_InventoryBuffer>()

		                                            System.Int32 length4 = .Length

		                                            if (length4 <= local8)
                                                        goto INSN_1833D4B06
                                                    endif

		                                            T item4 = .Item

		                                            T item5 = .Item

		                                            INSN_1833D46FF:

		                                            System.Boolean boolean12 = .HasComponent<ProjectM.Restricted_InventoryBuffer>(fromInventoryEntity) //(Entity entity)

		                                            if (boolean12 == False)
                                                        goto INSN_1833D47AF
                                                    endif

		                                            Unity.Entities.DynamicBuffer`1<ProjectM.Restricted_InventoryBuffer> buffer2 = .GetBuffer<ProjectM.Restricted_InventoryBuffer>(fromInventoryEntity) //(Entity entity)

		                                            System.Int32 length5 = .Length

		                                            if (length5 <= fromSlotIndex)
                                                        goto INSN_1833D4B06
                                                    endif

		                                            T item6 = .Item

		                                            T item7 = .Item

		                                            INSN_1833D47AF:
		                                            ulong local54 = 0

		                                            [instruction error - managed method being called is null]

		                                            [instruction error - managed method being called is null]

		                                            if (item7 != 0)
                                                        goto INSN_1833D47E9
                                                    endif
		                                            ulong local56 = 0

		                                            [instruction error - managed method being called is null]

		                                            if (item7 != 0)
                                                        goto INSN_1833D47E9
                                                    endif

		                                            INSN_1833D47E9:

		                                            if (item7 != 0)
                                                        goto INSN_1833D47FA
                                                    endif

		                                            INSN_1833D47FA:

		                                            System.Boolean boolean13 = local46.TryGetValue(item7, local56) //(TKey key, TValue& item)

		                                            if (boolean13 == False)
                                                        goto INSN_1833D487C
                                                    endif
		                                            ulong local58 = 0

		                                            [instruction error - managed method being called is null]

		                                            [instruction error - managed method being called is null]

		                                            if (boolean13 != False)
                                                        goto INSN_1833D4862
                                                    endif
		                                            ulong local60 = 0

		                                            [instruction error - managed method being called is null]

		                                            if (boolean13 != False)
                                                        goto INSN_1833D4862
                                                    endif

		                                            INSN_1833D4862:

		                                            if (boolean13 == False)
                                                        goto INSN_1833D487C
                                                    endif

		                                            INSN_1833D487C:

		                                            if (local8 == null)
                                                        goto INSN_1833D4B06
                                                    endif

		                                            local52.set_Item(boolean13, local60) //(Int32 index, T value)

		                                            local52.set_Item(local8, local60) //(Int32 index, T value)

		                                            ProjectM.InventoryUtilitiesServer.CreateInventoryChangedEvent()

		                                            ProjectM.InventoryUtilitiesServer.CreateInventoryChangedEvent()

		                                            ProjectM.InventoryUtilitiesServer.CreateInventoryChangedEvent()

		                                            ProjectM.InventoryUtilitiesServer.CreateInventoryChangedEvent()

		                                            INSN_1833D49DE:

		                                            System.Boolean boolean14 = ProjectM.InventoryUtilitiesServer.TryAddOrEquipItem()

		                                            if (boolean14 == False)
                                                        goto INSN_1833D4B30
                                                    endif

		                                            ProjectM.InventoryUtilitiesServer.ClearSlot()

		                                            if (local52 <= 0)
                                                        goto INSN_1833D4B35
                                                    endif

		                                            boolean14..ctor(local8) //(T value)

		                                            System.Boolean boolean15 = ProjectM.InventoryUtilitiesServer.TryAddItem()
		                                        endif
                                                
		                                        ulong local73 = 0
		                                        return local73

		                                        INSN_1833D4B30:

		                                        INSN_1833D4B35:



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Void Internal_TryAddItemAtSlot(Unity.Entities.EntityManager entityManager, Unity.Entities.DynamicBuffer`1<ProjectM.InventoryBuffer>& inventory, Unity.Entities.DynamicBuffer`1<ProjectM.Restricted_InventoryBuffer>& restrictedInventory, System.Int32 index, ProjectM.ItemData itemData, System.Int32& emptyIndex, System.Int32& maxStacks, System.Boolean onlyFillEmptySlots, System.Int32& stacksToAdd, Unity.Entities.Entity previousItemEntity, Unity.Entities.Entity target)

		T item = .Item

		System.Boolean isEmpty = restrictedInventory.IsEmpty

		if (isEmpty == False)

		    System.Int32 length = restrictedInventory.Length

		    T item2 = restrictedInventory.Item
		endif
        

		System.Boolean isEmpty2 = restrictedInventory.IsEmpty

		if (isEmpty2 != False)
            goto INSN_1833D2047
        endif

		[instruction error - managed method being called is null]

		if (isEmpty2 != False)
            goto INSN_1833D2047
        endif

		if ( != 0)
            goto INSN_1833D206B
        endif

		INSN_1833D2047:

		INSN_1833D206B:
		ulong local19 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (isEmpty2 == False)
            goto INSN_1833D20F1
        endif

		System.Boolean isEmpty3 = local19.IsEmpty

		if (isEmpty3 != False)
            goto INSN_1833D20E6
        endif

		[instruction error - managed method being called is null]

		if (isEmpty3 != False)
            goto INSN_1833D20E6
        endif

		INSN_1833D20E6:

		if (constant28 != 0xFFFFFFFFFFFFFFFF)
            goto INSN_1833D20F1
        endif
		isEmpty3.m_value = index

		INSN_1833D20F1:
		ulong local24 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (isEmpty3 == False)
            goto INSN_1833D2276
        endif

		[instruction error - managed method being called is null]

		if (isEmpty3 == False)
            goto INSN_1833D2276
        endif
		ulong local27 = 0

		System.Boolean isEmpty4 = local24.IsEmpty

		if (isEmpty4 != False)
            goto INSN_1833D2199
        endif
		ulong local29 = 0

		[instruction error - managed method being called is null]

		if (isEmpty4 != False)
            goto INSN_1833D2199
        endif

		INSN_1833D2199:

		if (local27 >= local24)
            goto INSN_1833D2276
        endif
		local24 -= local27
		local27 += isEmpty4
		isEmpty4 -= isEmpty4

		inventory.set_Item(index, local29) //(Int32 index, T value)

		[instruction error - managed method being called is null]

		if (isEmpty4 == False)
            goto INSN_1833D2228
        endif

		System.Boolean boolean = inventory.HasComponent<ProjectM.InventoryItem>()

		if (boolean == False)
            goto INSN_1833D2228
        endif

		if ( != 0)
            goto INSN_1833D2228
        endif

		ProjectM.Shared.DestroyUtility.Destroy()

		INSN_1833D2228:

		System.Boolean boolean2 = ProjectM.InventoryUtilitiesServer.TryGetInventoryBuffer()

		System.Boolean boolean3 = inventory.HasComponent<ProjectM.Restricted_InventoryBuffer>()

		if (boolean3 == False)
            goto INSN_1833D2276
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.Restricted_InventoryBuffer> buffer = inventory.GetBuffer<ProjectM.Restricted_InventoryBuffer>()
		restrictedInventory.m_Buffer = constant45

		INSN_1833D2276:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Boolean TryAddOrEquipItem(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap, Unity.Entities.Entity target, ProjectM.PrefabGUID itemType, System.Int32 itemStacks, System.Int32& remainingStacks, Unity.Entities.Entity previousItemEntity, System.Nullable`1<System.Int32> startIndex, System.Boolean onlyFillEmptySlots, System.Boolean onlyCheckOneSlot, System.Boolean dropRemainder)
		System.Int32 local11 = itemType.GuidHash
		System.Int32 96 = 96
		System.Int32 96 = 96
		ulong local17 = 0

		System.Boolean boolean = itemDataMap.TryGetValue()

		if (boolean != False)

		    System.Boolean boolean2 = itemDataMap.HasComponent<ProjectM.Equippable>()

		    if (boolean2 != False)

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.EquippableData>()

		        if (boolean3 != False)

		            System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equipment>()

		            if (boolean4 != False)

		                System.Boolean isEquipped = itemDataMap.IsEquipped()

		                if (isEquipped == False)
                            goto INSN_1833D3579
                        endif
		            endif
                    

		            System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantEquipment>()

		            if (boolean5 == False)
                        goto INSN_1833D3880
                    endif

		            System.Boolean isEquipped2 = itemDataMap.IsEquipped()

		            if (isEquipped2 != False)
                        goto INSN_1833D3880
                    endif

		            System.Boolean boolean6 = ProjectM.ServantEquipment.CanEquip()

		            if (boolean6 == False)
                        goto INSN_1833D3880
                    endif

		            INSN_1833D3579:

		            System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.ServantEquipment>()

		            System.Boolean isInventoryEquipped = ProjectM.EquipmentTypeExtensions.IsInventoryEquipped()

		            if (isInventoryEquipped == False)
                        goto INSN_1833D365A
                    endif

		            System.Boolean boolean8 = itemDataMap.HasComponent<ProjectM.ServantEquipment>(target) //(Entity entity)

		            if (boolean8 != False)
                        goto INSN_1833D365A
                    endif

		            System.Boolean boolean9 = ProjectM.InventoryUtilitiesServer.TryAddItem()

		            if (boolean9 == False)
                        goto INSN_1833D38F8
                    endif

		            if ( != local17)
                        goto INSN_1833D38F8
                    endif

		            INSN_1833D365A:
		            ulong local35 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            System.Boolean boolean10 = local35.Exists(local17) //(Entity entity)

		            if (boolean10 != False)
                        goto INSN_1833D36AD
                    endif

		            Unity.Entities.Entity entity = ProjectM.InventoryUtilitiesServer.CreateInventoryItemEntity()

		            INSN_1833D36AD:

		            System.Boolean boolean11 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equippable>()

		            if (boolean11 == False)
                        goto INSN_1833D38F8
                    endif

		            [instruction error - managed method being called is null]
		              = boolean11.

		            .SetEquipped()
		              = boolean11.
		              = boolean11.
		              = boolean11.
		              = boolean11.
		              = boolean11.
		              = boolean11.
		              = boolean11.
		              = boolean11.
		              = boolean11.
		              = boolean11.
		              = boolean11.
		              = boolean11.
		              = boolean11.

		            .SetEquipped()

		            .SetComponentData<ProjectM.ServantEquipment>()

		            .SetComponentData<ProjectM.Equippable>()
		        else

		            System.Boolean boolean12 = ProjectM.InventoryUtilitiesServer.TryAddItem()
		        else
		            ulong local48 = 0
		        endif
                
		        return local48



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static Unity.Entities.Entity CreateInventoryItemEntity(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap, ProjectM.PrefabGUID type)
		System.Int32 local3 = type.GuidHash
		ulong local4 = 0

		System.Boolean boolean = itemDataMap.TryGetValue()

		if (boolean != False)
		    ulong local6 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean != False)
                goto INSN_1833D1C76
            endif

		    Unity.Entities.Entity entity = .Instantiate(local4) //(Entity srcEntity)

		    System.Boolean boolean2 = .AddComponent<Unity.Entities.Disabled>(entity) //(Entity entity)
		    return entity
		endif
        

		System.String string = System.String.Format("Tried to create an inventory item of type '{0}', but the type which didn't exist! What? :(", boolean) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string) //(Object message)

		INSN_1833D1C76:
		ulong local14 = 0

		[instruction error - managed method being called is null]
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static Unity.Entities.Entity CreateInventoryItemEntity(EntityCommandBufferSafe commandBuffer, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap, ProjectM.PrefabGUID type)
		System.Int32 local3 = type.GuidHash
		ulong local4 = 0

		System.Boolean boolean = itemDataMap.TryGetValue()

		if (boolean != False)
		    ulong local6 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean != False)
                goto INSN_1833D1DB2
            endif

		    Unity.Entities.Entity entity = commandBuffer.Instantiate(local4) //(Entity e)
		    return entity
		endif
        

		System.String string = System.String.Format("Tried to create an inventory item of type '{0}', but the type didn't exist! What? :(", boolean) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string) //(Object message)

		INSN_1833D1DB2:
		ulong local13 = 0

		[instruction error - managed method being called is null]
		return string



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Boolean TryRemoveItem(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target, ProjectM.PrefabGUID type, System.Int32 stacks)
		System.Int32 local4 = type.GuidHash
		ulong local5 = 0
		ulong local6 = 0
		ulong local9 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventoryEntity(entityManager, target, local6) //(EntityManager entityManager, Entity entity, Entity& inventoryEntity)

		if (boolean != False)

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetBuffer<ProjectM.InventoryBuffer>(entityManager, local6, local5) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		    if (boolean2 != False)

		        Unity.Collections.NativeArray`1<T> nativeArray = entityManager.ToNativeArray(local5) //(Allocator allocator)

		        if (nativeArray > 0)
		            System.Void* local17 = nativeArray.m_Buffer

		            [instruction error - managed method being called is null]

		            if (nativeArray != 0)
		            endif
                    

		            if (nativeArray == 0)
		            endif
                    

		            if (local6 < stacks)

		                System.Boolean boolean3 = entityManager.HasComponent<ProjectM.Equipment>(target) //(Entity entity)

		                if (boolean3 == False)
                            goto INSN_1833D5A14
                        endif

		                ProjectM.Equipment componentData = entityManager.GetComponentData<ProjectM.Equipment>(target) //(Entity entity)
		                entityManager. = constant25
		                ProjectM.NetworkedEntity armorChestSlotEntity = componentData.ArmorChestSlotEntity
		                entityManager. = armorChestSlotEntity
		                ProjectM.NetworkedEntity weaponSlotEntity = componentData.WeaponSlotEntity
		                entityManager. = weaponSlotEntity
		                ProjectM.NetworkedEntity grimoireSlotEntity = componentData.GrimoireSlotEntity
		                entityManager. = grimoireSlotEntity
		                ProjectM.NetworkedEntity armorFootgearSlotEntity = componentData.ArmorFootgearSlotEntity
		                entityManager. = armorFootgearSlotEntity
		                ProjectM.NetworkedEntity armorLegsSlotEntity = componentData.ArmorLegsSlotEntity
		                entityManager. = armorLegsSlotEntity
		                ProjectM.NetworkedEntity clothChestSlotEntity = componentData.ClothChestSlotEntity
		                entityManager. = clothChestSlotEntity
		                ProjectM.NetworkedEntity clothLegsSlotEntity = componentData.ClothLegsSlotEntity
		                entityManager. = clothLegsSlotEntity
		                entityManager.m_EntityDataAccess = constant26
		                ProjectM.NetworkedEntity armorChestSlotEntity2 = componentData.ArmorChestSlotEntity
		                entityManager. = armorChestSlotEntity2
		                ProjectM.NetworkedEntity weaponSlotEntity2 = componentData.WeaponSlotEntity
		                entityManager. = weaponSlotEntity2
		                ProjectM.NetworkedEntity grimoireSlotEntity2 = componentData.GrimoireSlotEntity
		                entityManager. = grimoireSlotEntity2
		                ProjectM.NetworkedEntity armorFootgearSlotEntity2 = componentData.ArmorFootgearSlotEntity
		                entityManager. = armorFootgearSlotEntity2
		                ProjectM.NetworkedEntity armorLegsSlotEntity2 = componentData.ArmorLegsSlotEntity
		                entityManager. = armorLegsSlotEntity2
		                ProjectM.NetworkedEntity clothChestSlotEntity2 = componentData.ClothChestSlotEntity
		                entityManager. = clothChestSlotEntity2

		                System.Boolean isEquipped = entityManager.IsEquipped()

		                if (isEquipped == False)
                            goto INSN_1833D5A14
                        endif

		                ProjectM.NetworkedEntity equipmentEntity = .GetEquipmentEntity()
		                System.Int32 version = equipmentEntity._Entity.Version

		                Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		                System.Boolean boolean4 = ProjectM.InventoryUtilitiesServer.TryUnequipItem()
		                ulong local44 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (boolean4 == False)
                            goto INSN_1833D5A14
                        endif

		                ProjectM.Shared.DestroyUtility.Destroy()
		            else

		                ProjectM.InventoryUtilitiesServer.RemoveItemGetRemainder()

		                INSN_1833D5A14:
		            else
		                ulong local52 = 0
		            endif
                    
		            return local52



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Boolean TryUnequipAndAddItem(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap, Unity.Entities.Entity target, Unity.Entities.Entity inventoryTarget, System.Int32 toSlotIndex, Unity.Entities.Entity item, System.Nullable`1<EntityCommandBufferSafe> commandBuffer)
		ulong local8 = 0

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()

		if (boolean != False)

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.EquippableData>()

		    if (boolean2 != False)

		        System.Boolean boolean3 = ProjectM.InventoryUtilities.TryGetInventoryEntity(entityManager, target, target) //(EntityManager entityManager, Entity entity, Entity& inventoryEntity)

		        if (boolean3 != False)

		            System.Boolean boolean4 = EntityManagerExtensions.TryGetBuffer<ProjectM.InventoryBuffer>()

		            if (boolean4 != False)

		                if ( == 0xFFFFFFFFFFFFFFFF)

		                    System.Int32 length = entityManager.Length

		                    if ( < length)

		                        T item = entityManager.Item
		                        ulong local16 = 0

		                        [instruction error - managed method being called is null]

		                        [instruction error - managed method being called is null]

		                        if (item == 0)
                                    goto INSN_1833D65F5
                                endif
		                    endif
                            

		                    INSN_1833D65F5:

		                    System.Boolean boolean5 = ProjectM.InventoryUtilitiesServer.TryUnequipItem()

		                    if (boolean5 == False)
                                goto INSN_1833D66B1
                            endif

		                    System.Boolean isInventoryEquipped = ProjectM.EquipmentTypeExtensions.IsInventoryEquipped()

		                    if (isInventoryEquipped != False)
                                goto INSN_1833D66AD
                            endif

		                    entityManager..ctor()
		                    System.Int32 local21 = target.Index

		                    System.Boolean boolean6 = ProjectM.InventoryUtilitiesServer.TryAddItem()

		                    INSN_1833D66AD:
		                else
		                    ulong local25 = 0
		                endif
                        
		                return local25



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Boolean TryUnequipAndAddServantItem(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap, Unity.Entities.Entity target, Unity.Entities.Entity inventoryTarget, System.Int32 toSlotIndex, Unity.Entities.Entity item, System.Nullable`1<EntityCommandBufferSafe> commandBuffer)
		ulong local8 = 0

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()

		if (boolean != False)

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.EquippableData>()

		    if (boolean2 != False)

		        System.Boolean boolean3 = ProjectM.InventoryUtilities.TryGetInventoryEntity()

		        if (boolean3 != False)

		            System.Boolean boolean4 = EntityManagerExtensions.TryGetBuffer<ProjectM.InventoryBuffer>()

		            if (boolean4 != False)

		                if ( == 0xFFFFFFFFFFFFFFFF)

		                    System.Int32 length = .Length

		                    if ( < length)

		                        T item = .Item
		                        ulong local16 = 0

		                        [instruction error - managed method being called is null]

		                        [instruction error - managed method being called is null]

		                        if (item == 0)
                                    goto INSN_1833D68CA
                                endif
		                    endif
                            

		                    INSN_1833D68CA:
		                    System.Int32 96 = 96

		                    System.Boolean boolean5 = .HasComponent<ProjectM.ServantEquipment>(target) //(Entity entity)

		                    if (boolean5 == False)
                                goto INSN_1833D6AD4
                            endif

		                    ProjectM.ServantEquipment componentData = .GetComponentData<ProjectM.ServantEquipment>(target) //(Entity entity)

		                    System.Boolean isEquipped = .IsEquipped()

		                    if (isEquipped == False)
                                goto INSN_1833D6AD4
                            endif

		                    System.Boolean boolean6 = ProjectM.InventoryUtilitiesServer.UnequipServantItem()

		                    if (boolean6 == False)
                                goto INSN_1833D6AD4
                            endif

		                    System.Boolean isInventoryEquipped = ProjectM.EquipmentTypeExtensions.IsInventoryEquipped()

		                    if (isInventoryEquipped == False)
                                goto INSN_1833D6A4D
                            endif

		                    System.Boolean boolean7 = .HasComponent<ProjectM.ServantEquipment>(target) //(Entity entity)

		                    if (boolean7 == False)
                                goto INSN_1833D6AD0
                            endif

		                    INSN_1833D6A4D:

		                    ..ctor()

		                    System.Boolean boolean8 = ProjectM.InventoryUtilitiesServer.TryAddItem()

		                    INSN_1833D6AD0:
		                else
		                    ulong local37 = 0
		                endif
                        
		                return local37



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Boolean TryUnequipItem(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target, Unity.Entities.Entity item, System.Nullable`1<EntityCommandBufferSafe> commandBuffer)

		System.Boolean boolean = .HasComponent<ProjectM.Equipment>(target) //(Entity entity)

		if (boolean != False)

		    ProjectM.Equipment componentData = .GetComponentData<ProjectM.Equipment>()

		    System.Boolean isEquipped = .IsEquipped()

		    if (isEquipped != False)

		        System.Boolean boolean2 = ProjectM.InventoryUtilitiesServer.UnequipItem()
		    else
		        ulong local29 = 0
		    endif
            
		    return local29



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Boolean TryUnequipServantItem(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target, Unity.Entities.Entity item, System.Nullable`1<EntityCommandBufferSafe> commandBuffer)
		System.Int32 96 = 96

		System.Boolean boolean = .HasComponent<ProjectM.ServantEquipment>(target) //(Entity entity)

		if (boolean != False)

		    ProjectM.ServantEquipment componentData = .GetComponentData<ProjectM.ServantEquipment>(target) //(Entity entity)
		    ProjectM.NetworkedEntity weaponSlotEntity = componentData.WeaponSlotEntity
		    ProjectM.NetworkedEntity grimoireSlotEntity = componentData.GrimoireSlotEntity
		    ProjectM.NetworkedEntity armorFootgearSlotEntity = componentData.ArmorFootgearSlotEntity

		    System.Boolean isEquipped = .IsEquipped()

		    if (isEquipped != False)

		        System.Boolean boolean2 = ProjectM.InventoryUtilitiesServer.UnequipServantItem()
		    else
		        ulong local18 = 0
		    endif
            
		    return local18



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Boolean TryUnequipItem(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target, ProjectM.PrefabGUID type, System.Nullable`1<EntityCommandBufferSafe> commandBuffer)
		System.Int32 local4 = type.GuidHash

		System.Boolean boolean = .HasComponent<ProjectM.Equipment>(target) //(Entity entity)

		if (boolean != False)

		    ProjectM.Equipment componentData = .GetComponentData<ProjectM.Equipment>()

		    System.Boolean isEquipped = .IsEquipped()

		    if (isEquipped != False)

		        System.Boolean boolean2 = ProjectM.InventoryUtilitiesServer.UnequipItem()
		    else
		        ulong local30 = 0
		    endif
            
		    return local30



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Boolean UnequipItem(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target, System.Nullable`1<EntityCommandBufferSafe> commandBuffer, System.Boolean success, ProjectM.Equipment equipment, ProjectM.EquipmentType equipmentType)
		ulong local6 = 0

		ProjectM.NetworkedEntity equipmentEntity = .GetEquipmentEntity()
		System.Int32 version = equipmentEntity._Entity.Version

		Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		ulong local12 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean = Unity.Entities.Entity.op_Inequality(syncedEntityOrNull, syncedEntityOrNull) //(Entity lhs, Entity rhs)

		if (boolean != False)
		    ulong local15 = 0

		    syncedEntityOrNull.UnequipItem()

		    if ( == 0)
		        syncedEntityOrNull.Index = 
		        syncedEntityOrNull. = 
		        syncedEntityOrNull. = 
		        syncedEntityOrNull. = 
		        syncedEntityOrNull. = 
		        syncedEntityOrNull. = 
		        syncedEntityOrNull. = 
		        syncedEntityOrNull. = 
		        syncedEntityOrNull.Index = 
		        syncedEntityOrNull. = 
		        syncedEntityOrNull. = 
		        syncedEntityOrNull. = 
		        syncedEntityOrNull. = 
		        syncedEntityOrNull. = 
		        syncedEntityOrNull. = boolean

		        syncedEntityOrNull.SetComponentData<ProjectM.Equipment>(target, local15) //(Entity entity, T componentData)
		    else

		        T value = .Value

		        .SetComponent<ProjectM.Equipment>()
		    endif
            

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equippable>()

		    if (boolean2 == False)
                goto INSN_1833D74A2
            endif
		    ulong local19 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		      = boolean2.

		    if ( != 0)
                goto INSN_1833D7425
            endif

		    .SetComponentData<ProjectM.Equippable>(syncedEntityOrNull, local6) //(Entity entity, T componentData)

		    INSN_1833D7425:

		    T value2 = .Value

		    .SetComponent<ProjectM.Equippable>(syncedEntityOrNull, local6) //(Entity e, T component)

		    System.Boolean boolean3 = .Exists()

		    if (boolean3 == False)
                goto INSN_1833D74A2
            endif

		    if ( != 0)
                goto INSN_1833D74A6
            endif

		    ProjectM.Shared.DestroyUtility.Destroy()

		    INSN_1833D74A2:

		    INSN_1833D74A6:

		    T value3 = .Value

		    ProjectM.Shared.DestroyUtility.Destroy()
		else
		    boolean = success
		endif
        
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Boolean UnequipServantItem(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target, System.Nullable`1<EntityCommandBufferSafe> commandBuffer, System.Boolean success, ProjectM.ServantEquipment equipment, ProjectM.EquipmentType equipmentType)

		ProjectM.NetworkedEntity equipmentEntity = .GetEquipmentEntity()

		Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()
		ulong local12 = 0

		[instruction error - managed method being called is null]

		System.Boolean boolean = Unity.Entities.Entity.op_Inequality(syncedEntityOrNull, syncedEntityOrNull) //(Entity lhs, Entity rhs)

		if (boolean != False)
		    ulong local15 = 0

		    syncedEntityOrNull.UnequipItem()

		    if ( == 0)

		        syncedEntityOrNull.SetComponentData<ProjectM.ServantEquipment>(target, local15) //(Entity entity, T componentData)
		    else

		        T value = .Value

		        .SetComponent<ProjectM.ServantEquipment>()
		    endif
            

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equippable>()

		    if (boolean2 == False)
                goto INSN_1833D77D3
            endif
		    ulong local18 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		      = boolean2.

		    if ( != 0)
                goto INSN_1833D7762
            endif

		    .SetComponentData<ProjectM.Equippable>()

		    INSN_1833D7762:

		    T value2 = .Value

		    .SetComponent<ProjectM.Equippable>()

		    System.Boolean boolean3 = .Exists(syncedEntityOrNull) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_1833D77D3
            endif

		    if ( != 0)
                goto INSN_1833D77D7
            endif

		    ProjectM.Shared.DestroyUtility.Destroy()

		    INSN_1833D77D3:

		    INSN_1833D77D7:

		    T value3 = .Value

		    ProjectM.Shared.DestroyUtility.Destroy()
		else
		    boolean = success
		endif
        
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Boolean TryDropItem(Unity.Entities.EntityManager entityManager, Unity.Entities.EntityCommandBuffer commandBuffer, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataLookup, Unity.Entities.Entity target, ProjectM.PrefabGUID itemType, System.Int32 stacks)

		System.Boolean boolean = ProjectM.InventoryUtilitiesServer.TryPrepareDropItem()

		if (boolean != False)

		    ProjectM.InventoryUtilitiesServer.CreateDroppedItemEntity()
		else
		    ulong local16 = 0
		endif
        
		return local16



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Boolean TryDropRandomItem(Unity.Entities.EntityManager entityManager, Unity.Entities.EntityCommandBuffer commandBuffer, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataLookup, Unity.Entities.Entity target, ProjectM.PrefabGUID itemType, Unity.Mathematics.Random random, System.Int32 stacks)
		ulong local7 = 0

		System.Boolean boolean = ProjectM.InventoryUtilitiesServer.TryPrepareDropRandomItem()

		if (boolean != False)

		    ProjectM.InventoryUtilitiesServer.CreateDroppedItemEntity()
		else
		    ulong local17 = 0
		endif
        
		return local17



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Void CreateDroppedItemEntity(Unity.Entities.EntityManager entityManager, Unity.Entities.EntityCommandBuffer commandBuffer, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataLookup, Unity.Entities.Entity target, ProjectM.PrefabGUID itemType, System.Int32 stacks)
		ulong local8 = 0

		ProjectM.InventoryUtilitiesServer.CreateDroppedItemEntity()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Void CreateDroppedItemEntity(Unity.Entities.EntityManager entityManager, Unity.Entities.EntityCommandBuffer commandBuffer, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataLookup, Unity.Mathematics.float3 position, ProjectM.PrefabGUID itemType, System.Int32 stacks)
		ulong local6 = 0
		ulong local7 = 0

		if (NetworkedEntity != 0)

		    Unity.Entities.Entity entity = ProjectM.InventoryUtilitiesServer.CreateInventoryItemEntity()

		    [instruction error - managed method being called is null]
		      = entity.
		endif
        

		Unity.Entities.Entity entity2 = .CreateEntity()
		System.Single single = position.z

		single.AddComponent<ProjectM.DropItemAroundPosition>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Boolean TryPrepareDropItem(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataLookup, Unity.Entities.Entity target, ProjectM.PrefabGUID itemType, System.Int32 stacks, ProjectM.InventoryUtilitiesServer/DropItemPreparationResult& result)
		System.Int32 local6 = itemType.GuidHash
		ulong local7 = 0
		ulong local8 = 0

		System.Boolean boolean = .HasComponent<ProjectM.InventoryBuffer>(target) //(Entity entity)

		if (boolean != False)

		    System.Boolean boolean2 = ProjectM.InventoryUtilities.TryGetInventory()

		    if (boolean2 != False)

		        if ( > 0)

		            [instruction error - managed method being called is null]

		            if (boolean2 != False)
                        goto INSN_1833D4C8A
                    endif
		            local8 += 1
		            local7 += 24
		        endif
                
		        ulong local13 = 0
		        boolean2.m_value = local13
		        boolean2. = local13
		        boolean2. = local13
		        boolean2. = local13
		        ulong local14 = 0
		        return local14

		        INSN_1833D4C8A:
		        ulong local15 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (constant16 == 0)

		            System.Boolean boolean3 = ProjectM.InventoryUtilitiesServer.TryRemoveItem()

		            if (boolean3 != False)

		                if (constant13 <= 0)
                            goto INSN_1833D4D2E
                        endif
		                System.Int64 local19 = 1

		                INSN_1833D4D2E:
		                 -= constant15

		                ProjectM.InventoryUtilitiesServer.ClearSlot()

		                if (constant15 <= 0)
                            goto INSN_1833D4DD0
                        endif

		                local19..ctor()

		                System.Boolean boolean4 = ProjectM.InventoryUtilitiesServer.TryAddItem()

		                INSN_1833D4DD0:
		                boolean4.m_value = constant22
		                boolean4. = constant22
		            endif
                    
		            ulong local25 = 0
		            boolean.m_value = local25
		            boolean. = local25
		            boolean. = local25
		            boolean. = local25
		            ulong local26 = 0
		            return local26



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Boolean TryPrepareDropRandomItem(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataLookup, Unity.Entities.Entity target, System.Int32 stacks, Unity.Mathematics.Random random, ProjectM.InventoryUtilitiesServer/DropItemPreparationResult& result)
		ulong local7 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventory()

		if (boolean != False)
		    System.Int32 2 = 2

		    ..ctor(2) //(Allocator allocator)

		    if ( > 0)
		        System.Int32 0 = 0

		        System.Boolean boolean2 = local7.HasComponent<ProjectM.ItemData>()

		        if (boolean2 != False)

		            ProjectM.ItemData componentData = local7.GetComponentData<ProjectM.ItemData>()
		            ProjectM.ItemCategory itemCategory = componentData.ItemCategory

		            System.Boolean soulBound = local7.SoulBound

		            if (soulBound == False)

		                System.Boolean bloodBound = local7.BloodBound

		                if (bloodBound == False)
		                    ulong local18 = 0

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]

		                    if (bloodBound != False)

		                        .Add()
		                    endif
                            
		                    boolean2 += 1
		                endif
                        

		                System.Int32 length = .Length

		                if (length == 0)
                            goto INSN_1833D522B
                        endif

		                System.Int32 length2 = .Length
		                System.Int32 local22 = length2 * length2

		                System.Int32 item = .Item
		                ulong local24 = 0

		                [instruction error - managed method being called is null]
		                local22 = item

		                [instruction error - managed method being called is null]

		                if (item != 0)
                            goto INSN_1833D522B
                        endif

		                if (stacks <= 0)
                            goto INSN_1833D511E
                        endif
		                System.Boolean local26 = stacks < 

		                INSN_1833D511E:
		                 -= stacks

		                ProjectM.InventoryUtilitiesServer.ClearSlot(local24, target, item) //(EntityManager entityManager, Entity target, Int32 slotIndex)

		                if ( <= 0)
                            goto INSN_1833D51CD
                        endif

		                local24..ctor(target) //(T value)

		                System.Boolean boolean3 = ProjectM.InventoryUtilitiesServer.TryAddItem()

		                INSN_1833D51CD:
		                boolean3.m_value = constant36
		                boolean3. = constant36
		                System.Int64 local31 = 1
		                return local31

		                INSN_1833D522B:
		                ulong local32 = 0
		                local31.m_value = local32
		                local31. = local32
		                local31. = local32
		                local31. = local32
		            endif
                    
		            ulong local34 = 0
		            boolean.m_value = local34
		            boolean. = local34
		            boolean. = local34
		            boolean. = local34
		            ulong local35 = 0
		            return local35



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Void CreateDroppedItemEntity(Unity.Entities.EntityManager entityManager, Unity.Entities.EntityCommandBuffer commandBuffer, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataLookup, Unity.Entities.Entity target, ProjectM.PrefabGUID itemType, ProjectM.InventoryUtilitiesServer/DropItemPreparationResult preparationResult)

		if (NetworkedEntity != 0)

		    Unity.Entities.Entity entity = ProjectM.InventoryUtilitiesServer.CreateInventoryItemEntity()

		    [instruction error - managed method being called is null]
		      = entity.
		endif
        
		ulong local9 = 0

		Unity.Entities.Entity entity2 = commandBuffer.CreateEntity()

		Unity.Transforms.Translation componentData = commandBuffer.GetComponentData<Unity.Transforms.Translation>(local9) //(Entity entity)
		  = componentData.

		commandBuffer.AddComponent<ProjectM.DropItemAroundPosition>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Void CreateDroppedItemEntity(Unity.Entities.EntityManager entityManager, Unity.Entities.EntityCommandBuffer commandBuffer, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataLookup, Unity.Mathematics.float3 position, ProjectM.PrefabGUID itemType, ProjectM.InventoryUtilitiesServer/DropItemPreparationResult preparationResult)

		if (NetworkedEntity != 0)

		    Unity.Entities.Entity entity = ProjectM.InventoryUtilitiesServer.CreateInventoryItemEntity()

		    [instruction error - managed method being called is null]
		      = entity.
		endif
        

		Unity.Entities.Entity entity2 = commandBuffer.CreateEntity()
		ulong local12 = 0
		ulong local13 = 0
		System.Single single = position.z

		commandBuffer.AddComponent<ProjectM.DropItemAroundPosition>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Void RemoveItemGetRemainder(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target, ProjectM.PrefabGUID type, System.Int32 stacks, System.Int32& remainder, System.Boolean destroyItem)
		ulong local6 = 0

		ProjectM.InventoryUtilitiesServer.RemoveItemGetRemainder()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Void RemoveItemGetRemainder(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target, ProjectM.PrefabGUID type, System.Int32 stacks, System.Int32& remainder, Unity.Entities.Entity& itemEntity, System.Boolean destroyItem)
		System.Int32 local7 = type.GuidHash
		ulong local8 = 0
		ulong local9 = 0
		ulong local12 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventoryEntity()

		if (boolean != False)

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetBuffer<ProjectM.InventoryBuffer>(entityManager, target, local8) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		    if (boolean2 != False)

		        entityManager..ctor()

		        System.Int32 length = .Length

		        if (length > 0)

		            T item = .Item

		            [instruction error - managed method being called is null]

		            if (item != 0)

		                T item2 = .Item

		                T item3 = .Item

		                .Add(local9) //(T& value)
		            endif
                    
		            local9 += 1

		            System.Int32 length2 = .Length
		        endif
                
		        ulong local23 = 0

		        Unity.Collections.NativeSortExtension.Sort<ProjectM.InventoryUtilitiesServer/InventoryIndexByAmount, ProjectM.InventoryUtilitiesServer/InventoryIndexByAmountSorter>(local8, local23) //(NativeList`1 list, U comp)

		        System.Int32 length3 = .Length

		        if (length3 <= 0)
                    goto INSN_1833D279E
                endif

		        ProjectM.InventoryUtilitiesServer/InventoryIndexByAmount item4 = .Item
		        System.Int32 local26 = item4.Index

		        T item5 = .Item
		        System.Int32 local28 = item4.Index

		        T item6 = .Item
		        stacks -= stacks
		        local8 -= stacks

		        if (local8 == 0)
                    goto INSN_1833D262B
                endif
		        ulong local31 = 0
		        local28 = local7

		        ProjectM.InventoryUtilitiesServer.CreateInventoryChangedEvent()
		        ulong local32 = 0

		        INSN_1833D262B:

		        Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.EquippableData>()

		        if (boolean3 == False)
                    goto INSN_1833D26A5
                endif

		        if (boolean3 != True)
                    goto INSN_1833D26A5
                endif
		        ulong local36 = 0
		        local28 = local7

		        System.Boolean boolean4 = ProjectM.InventoryUtilitiesServer.TryUnequipItem()

		        INSN_1833D26A5:

		        System.Boolean boolean5 = .Exists(target) //(Entity entity)

		        if (boolean5 == False)
                    goto INSN_1833D26D9
                endif

		        ProjectM.Shared.DestroyUtility.Destroy()

		        INSN_1833D26D9:

		        System.Boolean boolean6 = ProjectM.InventoryUtilitiesServer.TryGetInventoryBuffer()
		        ulong local44 = 0

		        ProjectM.InventoryBuffer inventoryBuffer = ProjectM.InventoryUtilitiesServer.ClearSlot()

		        System.Boolean boolean7 = ProjectM.InventoryUtilitiesServer.TryGetInventoryBuffer()
		        System.Int32 local49 = item4.Index

		        .set_Item(local49, local8) //(Int32 index, T value)

		        if (stacks == 0)
                    goto INSN_1833D279E
                endif
		        local9 += 1

		        System.Int32 length4 = .Length

		        INSN_1833D279E:

		        if (stacks <= 0)
                    goto INSN_1833D289E
                endif

		        System.Boolean boolean8 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equipment>(local8, target, local8) //(EntityManager entityManager, Entity entity, T& component)

		        if (boolean8 == False)
                    goto INSN_1833D289E
                endif

		        System.Boolean isEquipped = .IsEquipped()

		        if (isEquipped == False)
                    goto INSN_1833D289E
                endif

		        ProjectM.NetworkedEntity equipmentEntity = .GetEquipmentEntity()

		        System.Boolean boolean9 = .TryGetSyncedEntity()

		        if (boolean9 == False)
                    goto INSN_1833D289E
                endif
		        ulong local59 = 0

		        System.Boolean boolean10 = ProjectM.InventoryUtilitiesServer.TryUnequipItem()

		        System.Boolean boolean11 = .Exists(target) //(Entity entity)

		        if (boolean11 == False)
                    goto INSN_1833D289B
                endif
		        ulong local64 = 0

		        ProjectM.Shared.DestroyUtility.Destroy(local8, target, local64) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)

		        INSN_1833D289B:

		        INSN_1833D289E:
		        boolean11.m_value = stacks
		    else
		        boolean.m_value = local9
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Boolean TryRemoveItem(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target, ProjectM.NetworkedEntity itemEntity, System.Int32 stacks, System.Boolean deleteIfNoStacks)
		ulong local6 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventoryEntity()

		if (boolean != False)

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetBuffer<ProjectM.InventoryBuffer>()

		    if (boolean2 != False)
		        ulong local11 = 0

		        System.Int32 length = .Length

		        if (length > 0)

		            T item = .Item

		            [instruction error - managed method being called is null]

		            if (item != 0)
                        goto INSN_1833D565A
                    endif
		            local11 += 1

		            System.Int32 length2 = .Length
		        endif
                
		        ulong local17 = 0
		        return local17

		        INSN_1833D565A:

		        T item2 = .Item

		        System.Boolean boolean3 = ProjectM.InventoryUtilitiesServer.TryRemoveItemAtIndex()
		    endif
            



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Boolean TryRemoveItem(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target, Unity.Entities.Entity itemEntity, System.Int32 stacks, System.Boolean deleteIfNoStacks)
		ulong local5 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventoryEntity()

		if (boolean != False)

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetBuffer<ProjectM.InventoryBuffer>()

		    if (boolean2 != False)
		        ulong local10 = 0

		        System.Int32 length = .Length

		        if (length > 0)

		            T item = .Item

		            [instruction error - managed method being called is null]

		            if (item != 0)
                        goto INSN_1833D5B7A
                    endif
		            local10 += 1

		            System.Int32 length2 = .Length
		        endif
                
		        ulong local16 = 0
		        return local16

		        INSN_1833D5B7A:

		        T item2 = .Item

		        System.Boolean boolean3 = ProjectM.InventoryUtilitiesServer.TryRemoveItemAtIndex()



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Boolean TryRemoveItemAtIndex(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target, ProjectM.PrefabGUID type, System.Int32 stacks, System.Int32 slotIndex, System.Boolean deleteIfNoStacks)
		System.Int32 local6 = type.GuidHash
		ulong local7 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventoryEntity()

		if (boolean != False)

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetBuffer<ProjectM.InventoryBuffer>()

		    if (boolean2 != False)

		        Unity.Collections.NativeArray`1<T> nativeArray = entityManager.AsNativeArray()
		        ulong local13 = 0

		        [instruction error - managed method being called is null]

		        if (nativeArray != 0)
		        endif
                

		        T item = entityManager.Item
		        ulong local15 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (item != 0)
                    goto INSN_1833D54EA
                endif
		        item -= stacks

		        if (item == stacks)
                    goto INSN_1833D549F
                endif
		        ulong local17 = 0

		        ProjectM.InventoryUtilitiesServer.CreateInventoryChangedEvent()

		        System.Boolean boolean3 = ProjectM.InventoryUtilitiesServer.TryGetInventoryBuffer()

		        entityManager.set_Item()

		        INSN_1833D549F:

		        T item2 = entityManager.Item
		        ulong local23 = 0

		        ProjectM.Shared.DestroyUtility.Destroy(entityManager, target, local23) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)

		        ProjectM.InventoryUtilitiesServer.ClearSlot(entityManager, target, local23) //(EntityManager entityManager, Entity target, Int32 slotIndex)
		    else
		        ulong local26 = 0
		    endif
            
		    return local26



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Boolean SplitItemStacks(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap, Unity.Entities.Entity inventoryOwner, System.Int32 slotIndex)
		ulong local4 = 0
		ulong local5 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventoryEntity(entityManager, inventoryOwner, local5) //(EntityManager entityManager, Entity entity, Entity& inventoryEntity)

		if (boolean != False)

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetBuffer<ProjectM.InventoryBuffer>()

		    if (boolean2 != False)

		        System.Int32 length = .Length

		        if (slotIndex < length)

		            T item = .Item
		            ulong local12 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (item == 0)
		                ulong local15 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (item == 0)

		                    if (constant23 > 1)

		                        System.Boolean boolean3 = ProjectM.InventoryUtilities.HasEmptySlots()

		                        if (boolean3 != False)
		                             -= constant26

		                            System.Boolean boolean4 = ProjectM.InventoryUtilitiesServer.TryAddItem()

		                            if (boolean4 != False)

		                                System.Boolean boolean5 = ProjectM.InventoryUtilitiesServer.TryRemoveItemAtIndex()
		                            else
		                                ulong local28 = 0
		                            endif
                                    
		                            return local28



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Void ClearSlot(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target, System.Int32 slotIndex)
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventoryEntity()

		if (boolean != False)

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetBuffer<ProjectM.InventoryBuffer>()

		    if (boolean2 != False)

		        T item = entityManager.Item

		        [instruction error - managed method being called is null]

		        if (item == 0)

		            if (get_Item != 0)

		                ProjectM.InventoryUtilitiesServer.CreateInventoryChangedEvent()
		            endif
                    
		            ulong local10 = 0

		            System.Boolean boolean3 = ProjectM.InventoryUtilities.TryGetInventoryEntity()

		            if (boolean3 != False)
                        goto INSN_1833D0FBD
                    endif

		            INSN_1833D0FBD:

		            System.Boolean boolean4 = EntityManagerExtensions.TryGetBuffer<ProjectM.InventoryBuffer>()

		            entityManager.set_Item(slotIndex, slotIndex) //(Int32 index, T value)
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static ProjectM.InventoryBuffer ClearSlot(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity target, ProjectM.InventoryBuffer item)

		[instruction error - managed method being called is null]

		if ( == 0)

		    if ( != 0)

		        ProjectM.InventoryUtilitiesServer.CreateInventoryChangedEvent()
		    endif
            
		    ulong local6 = 0
		    il2cppMethodInfo. = local6
		    il2cppMethodInfo. = local6
		    il2cppMethodInfo. = local6
		    entityManager.m_EntityDataAccess = constant7
		    return entityManager



	Generated Pseudocode:

	Declaring Type: ProjectM.InventoryUtilitiesServer
	static System.Void CopyInventory(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity source, Unity.Entities.Entity target)
		ulong local3 = 0
		ulong local4 = 0

		System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventoryEntity(entityManager, source, local4) //(EntityManager entityManager, Entity entity, Entity& inventoryEntity)

		if (boolean != False)

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetBuffer<ProjectM.InventoryBuffer>(entityManager, local4, local3) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		    if (boolean2 != False)

		        System.Boolean boolean3 = ProjectM.InventoryUtilities.TryGetInventoryEntity(entityManager, target, local4) //(EntityManager entityManager, Entity entity, Entity& inventoryEntity)

		        if (boolean3 != False)

		            System.Boolean boolean4 = EntityManagerExtensions.TryGetBuffer<ProjectM.InventoryBuffer>(entityManager, local4, local3) //(EntityManager entityManager, Entity entity, DynamicBuffer`1& buffer)

		            if (boolean4 != False)

		                .Clear()

		                System.Int32 length = .Length

		                if (length > 0)

		                    T item = .Item

		                    System.Int32 int32 = .Add()
		                    local4 += 1

		                    System.Int32 length2 = .Length
		                endif
                        
		                return


