Type: ProjectM.UI.DurabilityParent:
	Base Class: 
		StunShared.UI.StunGUIBehaviour

	Interfaces:
		StunShared.UI.IInitializeableUI

	Field: DurabilitySelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<DurabilityGridSelectionEntry,DurabilityGridSelectionEntry/Data>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: DurabilityEntryPrefab
		Type: DurabilityGridSelectionEntry
		Offset in Defining Type: 0x30
		Has Default: False

	Field: DurabilityLayout
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x38
		Has Default: False

	Field: DurabilityThreshold_Damaged
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: DurabilityThreshold_HeavyDamaged
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: DurabilityColor_Damaged
		Type: UnityEngine.Color
		Offset in Defining Type: 0x48
		Has Default: False

	Field: DurabilityColor_HeavyDamaged
		Type: UnityEngine.Color
		Offset in Defining Type: 0x58
		Has Default: False

	Field: DurabilityColor_Broken
		Type: UnityEngine.Color
		Offset in Defining Type: 0x68
		Has Default: False

	Field: DurabilitySprite_Weapon
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x78
		Has Default: False

	Field: DurabilitySprite_Grimoire
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x80
		Has Default: False

	Field: DurabilitySprite_Cloak
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x88
		Has Default: False

	Field: DurabilitySprite_Head
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x90
		Has Default: False

	Field: DurabilitySprite_Chest
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x98
		Has Default: False

	Field: DurabilitySprite_Leg
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: DurabilitySprite_Feet
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: DurabilitySprite_Gloves
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0xB0
		Has Default: False

	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02B7DC40
		Ram Offset 0x182b7ee40
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535

	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__16_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02B7DD40
		Ram Offset 0x182b7ef40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: DurabilityGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: DurabilityGridSelectionEntry/Data
			Default Value: 