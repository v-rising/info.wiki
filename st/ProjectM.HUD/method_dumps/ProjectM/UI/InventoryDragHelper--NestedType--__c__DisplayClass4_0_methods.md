Type: <>c__DisplayClass4_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryDragHelper/<>c__DisplayClass4_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.InventoryDragHelper/<>c__DisplayClass4_0
	System.Void <SetupUnequipItemSlot>b__0(System.Int32 itemIndex)
		System.Func`2<System.Int32,ProjectM.EquipmentType> getSlotEquipmentType = this.getSlotEquipmentType
		Unity.Entities.EntityManager entityManager = this.entityManager

		ProjectM.EquipmentType equipmentType = getSlotEquipmentType.Invoke(itemIndex) //(T arg)
		System.Int32 local6 = equipmentType.value__

		ProjectM.InventoryUtilities_Events.SendTryUnequipItem()
		return
		throw new System.NullReferenceException()


