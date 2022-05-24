Type: ProjectM.UI.EquipmentSubMenu:
	Base Class: 
		ProjectM.UI.HUDMenu

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		StunShared.UI.IInitializeableUI

	Nested Types:
		ProjectM.UI.EquipmentSubMenu/<>c

	Field: ArmorSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: WeaponSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: CloakSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: HeadSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: ControllerInputContexts
		Type: ProjectM.UI.InputContextsCollection
		Offset in Defining Type: 0x90
		Has Default: False

	Field: ItemEntryPrefab
		Type: ItemGridSelectionEntry
		Offset in Defining Type: 0x98
		Has Default: False

	Field: ArmorParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: WeaponParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: CloakParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: HeadParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: Sprite_Head
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: Sprite_Chest
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: Sprite_Legs
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: Sprite_Feet
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: Sprite_Weapon
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: Sprite_Cloak
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: Sprite_Gloves
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0xF0
		Has Default: False

	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02B81000
		Ram Offset 0x182b82200
		Virtual Method Slot: 4

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 9

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535

	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__17_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02B81430
		Ram Offset 0x182b82630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ItemGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ItemGridSelectionEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__17_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02B814E0
		Ram Offset 0x182b826e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ItemGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ItemGridSelectionEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__17_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02B81590
		Ram Offset 0x182b82790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ItemGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ItemGridSelectionEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__17_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02B81640
		Ram Offset 0x182b82840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ItemGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ItemGridSelectionEntry/Data
			Default Value: 