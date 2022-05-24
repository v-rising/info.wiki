Type: ProjectM.UI.StationBonusEntry:
	Base Class: 
		GridSelectionEntry

	Interfaces:

	Nested Types:
		ProjectM.UI.StationBonusEntry/Data

	Field: Sprite
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x70
		Has Default: False

	Field: BonusText
		Type: LocalizedText
		Offset in Defining Type: 0x78
		Has Default: False

	Field: BonusTitle
		Type: LocalizedText
		Offset in Defining Type: 0x80
		Has Default: False

	Field: BonusImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x88
		Has Default: False

	Field: BonusTextImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x90
		Has Default: False

	Field: Status
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x98
		Has Default: False

	Field: Color_Unlock
		Type: UnityEngine.Color
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: Color_Locked
		Type: UnityEngine.Color
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: LKey_Requirement
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: LKey_Bonus
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: LKey_FloorType
		Type: System.Nullable`1<StunLocalization.LocalizationKey>
		Offset in Defining Type: 0xE0
		Has Default: False

	Method: RefreshData:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00C45950
		Ram Offset 0x180c46550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.StationBonusEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.StationBonusEntry/Data
			Default Value: 
		Parameter 2:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 3:
			Name: parent
			Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.StationBonusEntry, ProjectM.UI.StationBonusEntry/Data>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D6050
		Ram Offset 0x1805d6c50
		Virtual Method Slot: 65535
