Type: <>c__DisplayClass1_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryDragHelper/<>c__DisplayClass1_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryDragHelper/<>c__DisplayClass1_0
	System.Void <SetupServantInventoryBeginDrag>b__0(System.Int32 itemIndex, UnityEngine.EventSystems.PointerEventData eventData)
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = this.inventorySelectionGroup

		System.Boolean boolean = inventorySelectionGroup.TryGetEntry()

		if (boolean != False)
		      = local4.
		    ulong local6 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (local4 != 0)
		        System.Func`2<Unity.Entities.Entity,ProjectM.Network.NetworkId> getFromInventory = this.getFromInventory
		        Unity.Entities.EntityManager entityManager = this.entityManager
		        Unity.Entities.Entity menuEntity = this.menuEntity

		        ProjectM.Network.NetworkId networkId = getFromInventory.Invoke(menuEntity) //(T arg)

		        ProjectM.UI.StunDragData.CreateAndSetInventoryDrag()
		        ProjectM.UISoundMapping soundMapping = this.soundMapping
		        Unity.Entities.EntityManager entityManager2 = this.entityManager

		        ProjectM.Audio.UIAudio.Play(entityManager2, soundMapping, 501) //(EntityManager entityManager, UISoundMapping soundMapping, UISoundType soundType)
		    endif
            
		    return
		    throw new System.NullReferenceException()


