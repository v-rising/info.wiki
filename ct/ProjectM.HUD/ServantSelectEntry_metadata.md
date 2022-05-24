Type: ServantSelectEntry:
	Base Class: 
		GridSelectionEntry

	Interfaces:

	Nested Types:
		ServantSelectEntry/State
		ServantSelectEntry/Data

	Field: Background_Normal
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Background_Hovered
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x78
		Has Default: False

	Field: Background_Selected
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x80
		Has Default: False

	Field: Background_Disabled
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x88
		Has Default: False

	Field: IssueColor_Default
		Type: UnityEngine.Color
		Offset in Defining Type: 0x90
		Has Default: False

	Field: IssueColor_AlreadyAssigned
		Type: UnityEngine.Color
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: IssueColor_InjuryDescription
		Type: UnityEngine.Color
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: Background
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: Name
		Type: LocalizedText
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: Power
		Type: LocalizedText
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: IssueText
		Type: LocalizedText
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: Prefab_MissionPerkEntry
		Type: MissionPerkEntry
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: Grid_MissionPerk
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: MissionPerkGroup
		Type: ProjectM.UI.GridSelectionGroup`2<MissionPerkEntry,MissionPerkEntry/Data>
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: LKey_Dead
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: LKey_HasItemsInInventory
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x108
		Has Default: False

	Field: LKey_AwayOnHunt
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x118
		Has Default: False

	Field: LKey_Recuperating
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x128
		Has Default: False

	Field: LKey_AlreadyAssigned
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x138
		Has Default: False

	Field: LKey_InjuredHeader
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x148
		Has Default: False

	Field: TimeKeys
		Type: ProjectM.UI.LocalizationTimeKeys
		Offset in Defining Type: 0x158
		Has Default: False

	Field: LocalizedTime
		Type: ProjectM.UI.LocalizedTimeBuilder
		Offset in Defining Type: 0x160
		Has Default: False

	Field: CurrentData
		Type: ServantSelectEntry/Data
		Offset in Defining Type: 0x230
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02383640
		Ram Offset 0x182384840
		Virtual Method Slot: 65535

	Method: RefreshData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02383750
		Ram Offset 0x182384950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ServantSelectEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ServantSelectEntry/Data
			Default Value: 
		Parameter 2:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 3:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 4:
			Name: parent
			Type: ProjectM.UI.GridSelectionGroup`2<ServantSelectEntry, ServantSelectEntry/Data>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5E540
		Ram Offset 0x181a5f740
		Virtual Method Slot: 65535

	Method: <Awake>b__23_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02383D90
		Ram Offset 0x182384f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: MissionPerkEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: MissionPerkEntry/Data
			Default Value: 