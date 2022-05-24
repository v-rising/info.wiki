Type: <>c__DisplayClass7_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryDragHelper/<>c__DisplayClass7_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryDragHelper/<>c__DisplayClass7_0
	System.Void <SetupEquipmentSlotBeginDrag>b__0(System.Int32 itemIndex, UnityEngine.EventSystems.PointerEventData eventData)
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> selectionGroup = this.selectionGroup

		System.Boolean boolean = selectionGroup.TryGetEntry()

		if (boolean != False)
		    ulong local6 = 0
		      = local4.

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (local4 == 0)
		          = local4.
		          = local6.
		        System.Func`2<System.Int32,ProjectM.EquipmentType> getSlotEquipmentType = this.getSlotEquipmentType

		        ProjectM.EquipmentType equipmentType = getSlotEquipmentType.Invoke(itemIndex) //(T arg)
		        ulong local10 = 0

		        [instruction error - managed method being called is null]

		        ProjectM.UI.StunDragData.SetData()
		        ProjectM.UISoundMapping soundMapping = this.soundMapping
		        Unity.Entities.EntityManager entityManager = this.entityManager

		        ProjectM.Audio.UIAudio.Play(entityManager, soundMapping, 501) //(EntityManager entityManager, UISoundMapping soundMapping, UISoundType soundType)
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()


