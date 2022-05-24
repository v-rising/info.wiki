Type: DropUtils


	Generated Pseudocode:

	Declaring Type: ProjectM.DropUtils
	static System.Void .cctor()
		ulong local0 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		. = random
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropUtils
	static System.Void DropInInventory(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity inventoryEntity, ProjectM.DropInInventoryOnSpawn dropInInventoryData, Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer> dropTables, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemDataDropGroup> itemGroupHashLookupMap, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.DropTableData> dropTableDataHashLookupMap, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemDataMap, ProjectM.ServerGameBalanceSettings& serverGameSettings)
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)

		ProjectM.DropUtils.DoDrops()

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item

		    T item2 = .Item

		    System.Boolean boolean = .TryGetValue(local8, local9) //(TKey key, TValue& item)

		    if (boolean != False)
		        System.Int64 local16 = 0x38000000
		        local16 += local9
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

	Declaring Type: ProjectM.DropUtils
	static System.Void DoDrops(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.DropTableData> dropTableDataHashLookupMap, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemDataDropGroup> itemGroupHashLookupMap, Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer>& dropTablesBuffer, ProjectM.DropTriggerType dropTrigger, Unity.Collections.NativeList`1<ProjectM.DropItemInfo>& droppedItems)
		ulong local6 = 0
		ulong local7 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item

		    System.Boolean boolean = dropTableDataHashLookupMap.TryGetValue()

		    if (boolean != False)

		        System.Boolean boolean2 = dropTableDataHashLookupMap.HasComponent<ProjectM.DropTableDataBuffer>()

		        if (boolean2 != False)

		            Unity.Entities.DynamicBuffer`1<ProjectM.DropTableDataBuffer> buffer = dropTableDataHashLookupMap.GetBuffer<ProjectM.DropTableDataBuffer>()

		            System.Int32 length2 = dropTableDataHashLookupMap.Length

		            if (length2 > 0)

		                ProjectM.DropUtils.DoDrop()
		            endif
                    
		            local7 += 1

		            System.Int32 length3 = .Length
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropUtils
	static System.Void GetItemsFromDropTable(ProjectM.Scripting.ServerGameManager game, Unity.Collections.NativeList`1<ProjectM.DropItemInfo>& droppedItems, Unity.Entities.DynamicBuffer`1<ProjectM.DropTableDataBuffer> tableDataBuffer)
		Unity.Entities.EntityManager _EntityManager = game._EntityManager

		ProjectM.DropUtils.DoDrop()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DropUtils
	static System.Void DoDrop(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemDataDropGroup> itemGroupHashLookupMap, Unity.Collections.NativeList`1<ProjectM.DropItemInfo>& droppedItems, Unity.Entities.DynamicBuffer`1<ProjectM.DropTableDataBuffer> tableDataBuffer, System.Single dropVarianceMin, System.Single dropVarianceMax, System.Nullable`1<Unity.Mathematics.Random> random)
		ulong local7 = 0

		System.Int32 length = tableDataBuffer.Length

		if (length > 0)

		    ProjectM.DropTableDataBuffer item = tableDataBuffer.Item
		      = .
		    . = local7

		    Unity.Mathematics.Random value = local7.Value

		    if ( != 0)

		        if ( == 0)
                    goto INSN_1824F3BC8
                endif

		        if (local7 != 1)
                    goto INSN_1824F3B62
                endif
		    endif
            
		    ulong local12 = 0

		    System.Int32 int32 = UnityEngine.Mathf.RoundToInt()

		    droppedItems.Add(local12) //(T& value)

		    INSN_1824F3B62:
		    local7 += 1

		    System.Int32 length2 = tableDataBuffer.Length
		endif
        
		return

		INSN_1824F3BC8:
		ulong local15 = 0

		System.Int32 int322 = UnityEngine.Mathf.RoundToInt()

		if (int322 <= 0)
            goto INSN_1824F3B62
        endif

		System.Boolean boolean = ProjectM.DropUtils.TryGetItemFromGroup()

		if (boolean == False)
            goto INSN_1824F3C6E
        endif

		droppedItems.Add(local15) //(T& value)

		INSN_1824F3C6E:

		if (boolean != False)
            goto INSN_1824F3BF0
        endif



	Generated Pseudocode:

	Declaring Type: ProjectM.DropUtils
	static System.Boolean TryGetItemFromGroup(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemDataDropGroup> itemGroupHashLookupMap, ProjectM.PrefabGUID groupGuid, ProjectM.PrefabGUID& itemGuid, System.Int32& quantity, ProjectM.DropItemType& type)
		System.Int32 local6 = groupGuid.GuidHash
		ulong local7 = 0
		itemGuid.GuidHash = local7
		ulong local8 = 0

		System.Boolean boolean = itemGroupHashLookupMap.TryGetValue()

		if (boolean == False)
		else

		    System.Boolean boolean2 = itemGroupHashLookupMap.HasComponent<ProjectM.ItemDataDropGroupBuffer>()

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.ItemDataDropGroupBuffer> buffer = itemGroupHashLookupMap.GetBuffer<ProjectM.ItemDataDropGroupBuffer>()

		        System.Int32 length = itemGroupHashLookupMap.Length

		        if (length > 0)

		            System.Int32 length2 = itemGroupHashLookupMap.Length

		            if (length2 <= 0)
                        goto INSN_1824F44A1
                    endif

		            T item = itemGroupHashLookupMap.Item
		            local8 += 1

		            System.Int32 length3 = itemGroupHashLookupMap.Length

		            INSN_1824F44A1:
		              = .
		            . = local8
		            ulong local18 = 0
		            System.Int32 local19 = local8 * local8

		            T item2 = local8.Item
		            local18 += 1

		            T item3 = local8.Item

		            if (local19 >= local8)
                        goto INSN_1824F4530
                    endif

		            T item4 = local8.Item

		            System.Boolean boolean3 = itemGroupHashLookupMap.ContainsKey(local8) //(TKey key)

		            if (boolean3 != False)
                        goto INSN_1824F460B
                    endif
		            itemGuid.GuidHash = local8

		            T item5 = itemGroupHashLookupMap.Item

		            T item6 = itemGroupHashLookupMap.Item

		            INSN_1824F460B:

		            System.Boolean boolean4 = ProjectM.DropUtils.TryGetItemFromGroup()
		        endif
                
		        return boolean4


