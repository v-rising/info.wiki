Type: <>c__DisplayClass2_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryDragHelper/<>c__DisplayClass2_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryDragHelper/<>c__DisplayClass2_0
	System.Void <SetupInventoryEndDrag>b__0(System.Int32 itemIndex)
		System.Func`1<ProjectM.Network.NetworkId> getToInventory = this.getToInventory
		ulong local3 = 0
		ulong local4 = 0

		ProjectM.Network.NetworkId networkId = getToInventory.Invoke()
		ulong local6 = 0

		System.Boolean boolean = ProjectM.UI.StunDragData.TryGetData<ProjectM.UI.InventoryDragData>(local3, local6) //(T& data, String type)

		if (boolean == False)
		    ulong local8 = 0

		    System.Boolean boolean2 = ProjectM.UI.StunDragData.TryGetData<ProjectM.UI.EquipmentDragData>(local3, local8) //(T& data, String type)

		    if (boolean2 != False)
		        ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = this.inventorySelectionGroup

		        System.Boolean boolean3 = inventorySelectionGroup.TryGetEntry(itemIndex, local4) //(Int32 index, T& entry)

		        if (boolean3 != False)
		            ulong local12 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]
		            Unity.Entities.EntityManager entityManager = this.entityManager

		            if (boolean3 != False)
                        goto INSN_1807FF806
                    endif

		            ProjectM.InventoryUtilities_Events.SendTryUnequipItem(entityManager, local3, itemIndex, networkId) //(EntityManager entityManager, EquipmentType equipmentType, Int32 toSlotIndex, NetworkId toInventory)
		        endif
                
		        return

		        INSN_1807FF806:

		        ProjectM.InventoryUtilities_Events.SendTryUnequipServantItem()
		        return
		    endif
            
		    Unity.Entities.EntityManager entityManager2 = this.entityManager

		    System.Boolean boolean4 = ProjectM.EventHelper.TryMoveToInventory(entityManager2, local3, local3, networkId, itemIndex) //(EntityManager entityManager, NetworkId fromInventory, Int32 fromIndex, NetworkId toInventory, Int32 toIndex)
		    return
		    throw new System.NullReferenceException()


