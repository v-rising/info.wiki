Type: CreateDropTableItemsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.CreateDropTableItemsJob
	System.Void ExecuteDropOnGround(Unity.Entities.DynamicBuffer`1<ProjectM.RelicDropped>& relicsDroppedBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer>& dropTablesBuffer, Unity.Transforms.Translation& translation, ProjectM.ServerGameBalanceSettings& serverGameSettings, ProjectM.DropTriggerType dropTrigger, Unity.Entities.Entity dropOwner)
		ulong local7 = 0
		ulong local8 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)
		  = relicsDroppedBuffer.

		this.DoDrop()

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item

		    if ( == 0)
                goto INSN_18248A431
            endif

		    T item2 = .Item

		    if ( == 2)

		        T item3 = .Item

		        System.Boolean boolean = .TryGetValue()

		        if (boolean != False)

		            T item4 = .Item

		            if (constant35 > 0)

		                Unity.Entities.Entity entity = .Instantiate(local7) //(Entity e)
		                  = this.

		                .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                [instruction error - managed method being called is null]
		                  = this.

		                .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		                [instruction error - managed method being called is null]
		                local8 += 1

		                T item5 = .Item
		            endif
                    
		        endif
                
		        local8 += 1

		        System.Int32 length2 = .Length
		    endif
            

		    .Dispose()
		    return

		    INSN_18248A431:

		    T item6 = .Item

		    T item7 = .Item

		    System.Boolean boolean2 = .TryGetValue(local7, local8) //(TKey key, TValue& item)

		    if (boolean2 == False)
                goto INSN_18248A51C
            endif
		      = relicsDroppedBuffer.
		    System.Int64 local29 = 0x70000000
		    local29 += local8
		      =  * .

		    INSN_18248A51C:

		    T item8 = local8.Item

		    ProjectM.DropInventorySystem.DropItem()



	Generated Pseudocode:

	Declaring Type: ProjectM.CreateDropTableItemsJob
	System.Void ExecuteDropInInventory(Unity.Entities.DynamicBuffer`1<ProjectM.RelicDropped>& relicsDroppedBuffer, Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap, Unity.Entities.Entity target, Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer> dropTablesBuffer, ProjectM.ServerGameBalanceSettings& serverGameSettings, ProjectM.DropTriggerType dropTrigger)
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)

		this.DoDrop()

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item

		    T item2 = .Item

		    System.Boolean boolean = .TryGetValue(local8, local9) //(TKey key, TValue& item)

		    if (boolean != False)
		        System.Int64 local17 = 0x38000000
		        local17 += local9
		          =  * .
		    endif
            

		    T item3 = .Item

		    System.Boolean boolean2 = ProjectM.InventoryUtilitiesServer.TryAddItem()
		    local9 += 1

		    System.Int32 length2 = .Length
		endif
        

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CreateDropTableItemsJob
	System.Void DoDrop(ProjectM.RelicSpawnType relicSpawnType, Unity.Entities.DynamicBuffer`1<ProjectM.RelicDropped>& relicsDroppedBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer>& dropTablesBuffer, ProjectM.DropTriggerType dropTrigger, Unity.Collections.NativeList`1<ProjectM.DropItemInfo>& droppedItems)
		ulong local6 = 0
		ulong local7 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = .

		    System.Boolean boolean = .TryGetValue()

		    if (boolean != False)

		        System.Boolean boolean2 = .HasComponent()

		        if (boolean2 != False)

		            Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		            System.Int32 length2 = .Length

		            if (length2 > 0)
		                ulong local18 = 0

		                System.Int32 length3 = .Length

		                if (length3 > 0)

		                    T item3 = .Item
		                    Unity.Mathematics.Random random = this.Random
		                    System.UInt32 local22 = random.state
		                    this.Random = local22

		                    if (random <= constant42)

		                        if (local7 != 0)

		                            ProjectM.RelicDropped item4 = relicsDroppedBuffer.Item

		                            if (item4 != 0)
                                        goto INSN_182489C7A
                                    endif
		                            System.Int64 local24 = 1

		                            relicsDroppedBuffer.set_Item(local7, local24) //(Int32 index, T value)
		                        endif
                                
		                        System.UInt32 local25 = random.state

		                        if (random == 0)
                                    goto INSN_182489C57
                                endif

		                        if (random == 0)
                                    goto INSN_182489D02
                                endif

		                        if (local25 != 1)
                                    goto INSN_182489C7A
                                endif

		                        INSN_182489C57:

		                        dropTablesBuffer.Add(local6) //(T& value)
		                    endif
                            
		                    local18 += 1

		                    System.Int32 length4 = .Length
		                endif
                        
		                local7 += 1

		                System.Int32 length5 = .Length
		            endif
                    
		            return

		            INSN_182489D02:

		            if (length <= 0)
                        goto INSN_182489C7A
                    endif

		            System.Boolean boolean3 = this.TryGetItemFromGroup()

		            if (boolean3 == False)
                        goto INSN_182489D67
                    endif

		            dropTablesBuffer.Add(local6) //(T& value)

		            INSN_182489D67:

		            if (boolean3 != False)
                        goto INSN_182489D10
                    endif



	Generated Pseudocode:

	Declaring Type: ProjectM.CreateDropTableItemsJob
	System.Boolean TryGetItemFromGroup(ProjectM.PrefabGUID groupGuid, ProjectM.PrefabGUID& itemGuid, System.Int32& quantity, ProjectM.DropItemType& type)
		System.Int32 local5 = groupGuid.GuidHash
		ulong local6 = 0
		itemGuid.GuidHash = local6
		ulong local7 = 0
		quantity.m_value = local7

		System.Boolean boolean = .TryGetValue()

		if (boolean == False)
		else

		    System.Boolean boolean2 = this.HasComponent()

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<T> item = this.Item

		        System.Int32 length = this.Length

		        if (length > 0)

		            System.Int32 length2 = this.Length

		            if (length2 <= 0)
                        goto INSN_18248A6E1
                    endif

		            T item2 = this.Item
		            local7 += 1

		            System.Int32 length3 = this.Length

		            INSN_18248A6E1:
		            Unity.Mathematics.Random random = this.Random
		            System.UInt32 local18 = random.state
		            System.UInt32 local19 = random.state
		            this.Random = local18
		            ulong local20 = 0
		            System.UInt32 local21 = local19 * local7

		            T item3 = local18.Item
		            local20 += 1

		            T item4 = local18.Item

		            if (local21 >= local7)
                        goto INSN_18248A740
                    endif

		            T item5 = local18.Item

		            System.Boolean boolean3 = .ContainsKey(local7) //(TKey key)

		            if (boolean3 != False)
                        goto INSN_18248A81C
                    endif
		            itemGuid.GuidHash = local7

		            T item6 = .Item
		            quantity.m_value = item6

		            T item7 = .Item

		            INSN_18248A81C:

		            System.Boolean boolean4 = this.TryGetItemFromGroup()
		        endif
                
		        return boolean4


