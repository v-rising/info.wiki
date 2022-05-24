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
		File Offset 0x023F4080
		Ram Offset 0x1823f5280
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
		File Offset 0x023F44F0
		Ram Offset 0x1823f56f0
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
		File Offset 0x023F41A0
		Ram Offset 0x1823f53a0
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
		File Offset 0x023F4610
		Ram Offset 0x1823f5810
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
		File Offset 0x023F4F20
		Ram Offset 0x1823f6120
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
		File Offset 0x023F3F60
		Ram Offset 0x1823f5160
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
		File Offset 0x023F43C0
		Ram Offset 0x1823f55c0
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
		File Offset 0x023F3E40
		Ram Offset 0x1823f5040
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
		File Offset 0x023F42A0
		Ram Offset 0x1823f54a0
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
		File Offset 0x023F4B20
		Ram Offset 0x1823f5d20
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
		File Offset 0x023F4720
		Ram Offset 0x1823f5920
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