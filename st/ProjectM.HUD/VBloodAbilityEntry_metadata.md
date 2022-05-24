Type: ProjectM.UI.VBloodAbilityEntry:
	Base Class: 
		GridSelectionEntry

	Interfaces:

	Nested Types:
		ProjectM.UI.VBloodAbilityEntry/Data

	Field: AbilityEntry
		Type: ProjectM.UI.AbilityBarEntry
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Header
		Type: LocalizedText
		Offset in Defining Type: 0x78
		Has Default: False

	Field: SelectedBackground
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x80
		Has Default: False

	Field: HighlightedBackground
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x88
		Has Default: False

	Field: Button
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x90
		Has Default: False

	Field: IsUnlocked
		Type: System.Boolean
		Offset in Defining Type: 0x98
		Has Default: False

	Field: AbilityType
		Type: ProjectM.UI.VBloodAbilityType
		Offset in Defining Type: 0x9C
		Has Default: False

	Field: EmptyBackgroundSprite_Basic
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: EmptyBackgroundSprite_Ultimate
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: KeybindRect
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xB0
		Has Default: False

	Method: SetData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5B50
		Ram Offset 0x1805d6750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: ProjectM.UI.VBloodAbilityEntry/Data
			Default Value: 
		Parameter 1:
			Name: currentMana
			Type: System.Nullable`1<System.Single>
			Default Value: 
		Parameter 2:
			Name: inputSystem
			Type: ProjectM.InputSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D6050
		Ram Offset 0x1805d6c50
		Virtual Method Slot: 65535
