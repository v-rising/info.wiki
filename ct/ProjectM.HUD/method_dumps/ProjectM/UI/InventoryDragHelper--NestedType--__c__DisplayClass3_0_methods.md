Type: <>c__DisplayClass3_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryDragHelper/<>c__DisplayClass3_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryDragHelper/<>c__DisplayClass3_0
	System.Void <SetupServantInventoryEndDrag>b__0(System.Int32 itemIndex)
		System.Func`2<Unity.Entities.Entity,ProjectM.Network.NetworkId> getToInventory = this.getToInventory
		ulong local3 = 0
		ulong local4 = 0
		Unity.Entities.Entity menuEntity = this.menuEntity

		ProjectM.Network.NetworkId networkId = getToInventory.Invoke(menuEntity) //(T arg)
		ulong local7 = 0

		System.Boolean boolean = ProjectM.UI.StunDragData.TryGetData<ProjectM.UI.InventoryDragData>(local3, local7) //(T& data, String type)

		if (boolean == False)
		    ulong local9 = 0

		    System.Boolean boolean2 = ProjectM.UI.StunDragData.TryGetData<ProjectM.UI.EquipmentDragData>(local3, local9) //(T& data, String type)

		    if (boolean2 != False)
		        ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = this.inventorySelectionGroup

		        System.Boolean boolean3 = inventorySelectionGroup.TryGetEntry(itemIndex, local4) //(Int32 index, T& entry)

		        if (boolean3 != False)
		            ulong local13 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]
		            Unity.Entities.EntityManager entityManager = this.entityManager

		            if (boolean3 != False)
                        goto INSN_181D667EA
                    endif

		            ProjectM.InventoryUtilities_Events.SendTryUnequipItem(entityManager, local3, itemIndex, networkId) //(EntityManager entityManager, EquipmentType equipmentType, Int32 toSlotIndex, NetworkId toInventory)
		        endif
                
		        return

		        INSN_181D667EA:

		        ProjectM.InventoryUtilities_Events.SendTryUnequipServantItem()
		        return
		    endif
            
		    Unity.Entities.EntityManager entityManager2 = this.entityManager

		    System.Boolean boolean4 = ProjectM.EventHelper.TryMoveToInventory(entityManager2, local3, local3, networkId, itemIndex) //(EntityManager entityManager, NetworkId fromInventory, Int32 fromIndex, NetworkId toInventory, Int32 toIndex)
		    return
		    throw new System.NullReferenceException()


