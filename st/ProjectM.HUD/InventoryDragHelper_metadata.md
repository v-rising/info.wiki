Type: ProjectM.UI.InventoryDragHelper:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.UI.InventoryDragHelper/<>c__DisplayClass0_0
		ProjectM.UI.InventoryDragHelper/<>c__DisplayClass1_0
		ProjectM.UI.InventoryDragHelper/<>c__DisplayClass2_0
		ProjectM.UI.InventoryDragHelper/<>c__DisplayClass3_0
		ProjectM.UI.InventoryDragHelper/<>c__DisplayClass4_0
		ProjectM.UI.InventoryDragHelper/<>c__DisplayClass5_0
		ProjectM.UI.InventoryDragHelper/<>c__DisplayClass6_0
		ProjectM.UI.InventoryDragHelper/<>c__DisplayClass7_0
		ProjectM.UI.InventoryDragHelper/<>c__DisplayClass8_0

	Method: SetupInventoryBeginDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CBF0A0
		Ram Offset 0x180cbfca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: inventorySelectionGroup
			Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry, ItemGridSelectionEntry/Data>
			Default Value: 
		Parameter 2:
			Name: getFromInventory
			Type: System.Func`1<ProjectM.Network.NetworkId>
			Default Value: 
		Parameter 3:
			Name: soundMapping
			Type: ProjectM.UISoundMapping
			Default Value: 
	Method: SetupServantInventoryBeginDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CBF510
		Ram Offset 0x180cc0110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: inventorySelectionGroup
			Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry, ItemGridSelectionEntry/Data>
			Default Value: 
		Parameter 2:
			Name: menuEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: getFromInventory
			Type: System.Func`2<Unity.Entities.Entity, ProjectM.Network.NetworkId>
			Default Value: 
		Parameter 4:
			Name: soundMapping
			Type: ProjectM.UISoundMapping
			Default Value: 
	Method: SetupInventoryEndDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CBF1C0
		Ram Offset 0x180cbfdc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: inventorySelectionGroup
			Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry, ItemGridSelectionEntry/Data>
			Default Value: 
		Parameter 2:
			Name: getToInventory
			Type: System.Func`1<ProjectM.Network.NetworkId>
			Default Value: 
		Parameter 3:
			Name: soundMapping
			Type: ProjectM.UISoundMapping
			Default Value: 
	Method: SetupServantInventoryEndDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CBF630
		Ram Offset 0x180cc0230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: inventorySelectionGroup
			Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry, ItemGridSelectionEntry/Data>
			Default Value: 
		Parameter 2:
			Name: menuEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: getToInventory
			Type: System.Func`2<Unity.Entities.Entity, ProjectM.Network.NetworkId>
			Default Value: 
		Parameter 4:
			Name: soundMapping
			Type: ProjectM.UISoundMapping
			Default Value: 
	Method: SetupUnequipItemSlot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CBFF40
		Ram Offset 0x180cc0b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: selectionGroup
			Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry, ItemGridSelectionEntry/Data>
			Default Value: 
		Parameter 2:
			Name: getSlotEquipmentType
			Type: System.Func`2<System.Int32, ProjectM.EquipmentType>
			Default Value: 
	Method: SetupEquipmentSlotEndDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CBEF80
		Ram Offset 0x180cbfb80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 2:
			Name: selectionGroup
			Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry, ItemGridSelectionEntry/Data>
			Default Value: 
		Parameter 3:
			Name: soundMapping
			Type: ProjectM.UISoundMapping
			Default Value: 
	Method: SetupServantEquipmentSlotEndDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CBF3E0
		Ram Offset 0x180cbffe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 2:
			Name: selectionGroup
			Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry, ItemGridSelectionEntry/Data>
			Default Value: 
		Parameter 3:
			Name: servantEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: soundMapping
			Type: ProjectM.UISoundMapping
			Default Value: 
	Method: SetupEquipmentSlotBeginDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CBEE60
		Ram Offset 0x180cbfa60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: selectionGroup
			Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry, ItemGridSelectionEntry/Data>
			Default Value: 
		Parameter 2:
			Name: getSlotEquipmentType
			Type: System.Func`2<System.Int32, ProjectM.EquipmentType>
			Default Value: 
		Parameter 3:
			Name: soundMapping
			Type: ProjectM.UISoundMapping
			Default Value: 
	Method: SetupServantEquipmentSlotBeginDrag:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CBF2C0
		Ram Offset 0x180cbfec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: selectionGroup
			Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry, ItemGridSelectionEntry/Data>
			Default Value: 
		Parameter 2:
			Name: servantEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: getSlotEquipmentType
			Type: System.Func`2<System.Int32, ProjectM.EquipmentType>
			Default Value: 
		Parameter 4:
			Name: soundMapping
			Type: ProjectM.UISoundMapping
			Default Value: 
	Method: SetupStandardInventorySubMenu:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CBFB40
		Ram Offset 0x180cc0740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 2:
			Name: inventorySubMenu
			Type: ProjectM.UI.InventorySubMenu
			Default Value: 
		Parameter 3:
			Name: getFromInventory
			Type: System.Func`1<ProjectM.Network.NetworkId>
			Default Value: 
		Parameter 4:
			Name: soundMapping
			Type: ProjectM.UISoundMapping
			Default Value: 
	Method: SetupServantInventorySubMenu:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CBF740
		Ram Offset 0x180cc0340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 2:
			Name: inventorySubMenu
			Type: ProjectM.UI.ServantInventorySubMenu
			Default Value: 
		Parameter 3:
			Name: menuEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: getServantTarget
			Type: System.Func`2<Unity.Entities.Entity, Unity.Entities.Entity>
			Default Value: 
		Parameter 5:
			Name: getFromInventory
			Type: System.Func`2<Unity.Entities.Entity, ProjectM.Network.NetworkId>
			Default Value: 
		Parameter 6:
			Name: soundMapping
			Type: ProjectM.UISoundMapping
			Default Value: 