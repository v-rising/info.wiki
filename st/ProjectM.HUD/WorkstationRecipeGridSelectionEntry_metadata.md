Type: WorkstationRecipeGridSelectionEntry:
	Base Class: 
		GridSelectionEntry

	Interfaces:

	Nested Types:
		WorkstationRecipeGridSelectionEntry/Data

	Field: QueuedCountText
		Type: LocalizedText
		Offset in Defining Type: 0x70
		Has Default: False

	Field: ItemNameText
		Type: LocalizedText
		Offset in Defining Type: 0x78
		Has Default: False

	Field: TimeRemainingText
		Type: LocalizedText
		Offset in Defining Type: 0x80
		Has Default: False

	Field: TimeKeys
		Type: ProjectM.UI.LocalizationTimeKeys
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _LocalizedTime
		Type: ProjectM.UI.LocalizedTimeBuilder
		Offset in Defining Type: 0x90
		Has Default: False

	Field: ItemIcon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x160
		Has Default: False

	Field: ButtonComponent
		Type: UnityEngine.UI.Button
		Offset in Defining Type: 0x168
		Has Default: False

	Field: NotUnlockedBackground
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x170
		Has Default: False

	Field: ProgressBackground
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x178
		Has Default: False

	Field: ProgressImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x180
		Has Default: False

	Field: NotUnlockedIcon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x188
		Has Default: False

	Field: UpgradeIcon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x190
		Has Default: False

	Field: IconRarityBackground
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x198
		Has Default: False

	Field: EntryId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x1A0
		Has Default: False

	Field: AlreadyUnlocked
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1A4
		Has Default: False

	Field: InQueue
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1B4
		Has Default: False

	Field: ItemLevelRaritySettings
		Type: ProjectM.UI.ItemLevelRaritySettings
		Offset in Defining Type: 0x1C8
		Has Default: False

	Field: RarityAlpha
		Type: System.Single
		Offset in Defining Type: 0x1D0
		Has Default: False

	Field: BackgroundSprite_NotUnlocked
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x1D8
		Has Default: False

	Field: Sprite_NotUnlocked_Servant
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x1E0
		Has Default: False

	Field: Sprite_NotUnlocked_Tech
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x1E8
		Has Default: False

	Field: Alpha_NotUnlocked
		Type: System.Byte
		Offset in Defining Type: 0x1F0
		Has Default: False

	Field: Requirements
		Type: System.Collections.Generic.List`1<CostData>
		Offset in Defining Type: 0x1F8
		Has Default: False

	Field: IsUnlocked
		Type: System.Boolean
		Offset in Defining Type: 0x200
		Has Default: False

	Method: RefreshData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DC960
		Ram Offset 0x1805dd560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: WorkstationRecipeGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: WorkstationRecipeGridSelectionEntry/Data
			Default Value: 
		Parameter 2:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 3:
			Name: parent
			Type: ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry, WorkstationRecipeGridSelectionEntry/Data>
			Default Value: 
	Method: GetTimeString:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x005DC7D0
		Ram Offset 0x1805dd3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timeLeft
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005DD320
		Ram Offset 0x1805ddf20
		Virtual Method Slot: 65535
