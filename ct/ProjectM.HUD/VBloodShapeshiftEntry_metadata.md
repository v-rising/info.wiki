Type: ProjectM.UI.VBloodShapeshiftEntry:
	Base Class: 
		GridSelectionEntry

	Interfaces:

	Nested Types:
		ProjectM.UI.VBloodShapeshiftEntry/Data

	Field: UndiscoveredFormKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x70
		Has Default: False

	Field: ShapeShiftKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x80
		Has Default: False

	Field: AbilityEntry
		Type: ProjectM.UI.AbilityBarEntry
		Offset in Defining Type: 0x90
		Has Default: False

	Field: SelectedBackground
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x98
		Has Default: False

	Field: IsUnlocked
		Type: System.Boolean
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: KeybindImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: KeybindBackground
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: KeybindText
		Type: LocalizedText
		Offset in Defining Type: 0xB8
		Has Default: False

	Method: SetData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60E00
		Ram Offset 0x181a62000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: ProjectM.UI.VBloodShapeshiftEntry/Data
			Default Value: 
		Parameter 1:
			Name: inputSystem
			Type: ProjectM.InputSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5E540
		Ram Offset 0x181a5f740
		Virtual Method Slot: 65535
