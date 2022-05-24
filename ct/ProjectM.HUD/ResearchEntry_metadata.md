Type: ResearchEntry:
	Base Class: 
		GridSelectionEntry

	Interfaces:

	Nested Types:
		ResearchEntry/ResearchStatus
		ResearchEntry/Data

	Field: Selected
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x70
		Has Default: False

	Field: StatusText
		Type: LocalizedText
		Offset in Defining Type: 0x78
		Has Default: False

	Field: ItemIcon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x80
		Has Default: False

	Field: ButtonComponent
		Type: UnityEngine.UI.Button
		Offset in Defining Type: 0x88
		Has Default: False

	Field: TreeNodes
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x90
		Has Default: False

	Field: BiggerTreeIcon
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x98
		Has Default: False

	Field: EntryId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: Color_Normal
		Type: UnityEngine.Color
		Offset in Defining Type: 0xA4
		Has Default: False

	Field: Color_Selected
		Type: UnityEngine.Color
		Offset in Defining Type: 0xB4
		Has Default: False

	Field: Color_Unlocked
		Type: UnityEngine.Color
		Offset in Defining Type: 0xC4
		Has Default: False

	Field: Color_Restricted
		Type: UnityEngine.Color
		Offset in Defining Type: 0xD4
		Has Default: False

	Field: Color_OutOfStation
		Type: UnityEngine.Color
		Offset in Defining Type: 0xE4
		Has Default: False

	Field: BackgroundSprite_Unlocked
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: BackgroundSprite_Teachable
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x100
		Has Default: False

	Field: BackgroundSprite_Insertable
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x108
		Has Default: False

	Field: BackgroundSprite_Normal
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x110
		Has Default: False

	Field: Image_QuestionMark
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x118
		Has Default: False

	Field: Highlighted
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x120
		Has Default: False

	Field: UpdatedData
		Type: ResearchEntry/Data
		Offset in Defining Type: 0x128
		Has Default: False

	Field: LKey_Researching
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1A0
		Has Default: False

	Field: LKey_Queued
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1B0
		Has Default: False

	Field: LKey_Available
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1C0
		Has Default: False

	Field: LKey_Shareable
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1D0
		Has Default: False

	Field: TreeParent
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x1E0
		Has Default: False

	Field: TreeLine
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x1E8
		Has Default: False

	Method: RefreshData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0273F590
		Ram Offset 0x182740790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ResearchEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ResearchEntry/Data
			Default Value: 
		Parameter 2:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 3:
			Name: parent
			Type: ProjectM.UI.GridSelectionGroup`2<ResearchEntry, ResearchEntry/Data>
			Default Value: 
		Parameter 4:
			Name: isBloodAltar
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5E540
		Ram Offset 0x181a5f740
		Virtual Method Slot: 65535
