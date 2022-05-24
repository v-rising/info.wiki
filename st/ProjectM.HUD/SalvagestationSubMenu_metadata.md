Type: ProjectM.UI.SalvagestationSubMenu:
	Base Class: 
		ProjectM.UI.HUDMenu

	Interfaces:
		StunShared.UI.IInitializeableUI

	Nested Types:
		ProjectM.UI.SalvagestationSubMenu/<>c

	Field: CastleFloorsLocalizationKeys
		Type: ProjectM.UI.CastleFloorsLocalizationKeys
		Offset in Defining Type: 0x70
		Has Default: False

	Field: FakeTooltip
		Type: ProjectM.UI.FakeTooltip
		Offset in Defining Type: 0x78
		Has Default: False

	Field: TooltipAnchor
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x80
		Has Default: False

	Field: TooltipAnchor_Recipes
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x88
		Has Default: False

	Field: ControllerInputContexts
		Type: ProjectM.UI.InputContextsCollection
		Offset in Defining Type: 0x90
		Has Default: False

	Field: StationName
		Type: LocalizedText
		Offset in Defining Type: 0x98
		Has Default: False

	Field: StationDescription
		Type: LocalizedText
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: RefinementProgress
		Type: ProjectM.UI.CraftingProgress
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: ToggleButton_Active
		Type: UnityEngine.UI.Button
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: ToggleButton_Inactive
		Type: UnityEngine.UI.Button
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: ToggleButtonText
		Type: LocalizedText
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: StationStatusText
		Type: LocalizedText
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: StatusTextNormalColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: StatusTextErrorColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: BonusesSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.StationBonusEntry,ProjectM.UI.StationBonusEntry/Data>
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: BonusesParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: BonusEntryPrefab
		Type: ProjectM.UI.StationBonusEntry
		Offset in Defining Type: 0x100
		Has Default: False

	Field: InputInventorySelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x108
		Has Default: False

	Field: OutputInventorySelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x110
		Has Default: False

	Field: ItemInputsParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x118
		Has Default: False

	Field: ItemInputEntryPrefab
		Type: ItemGridSelectionEntry
		Offset in Defining Type: 0x120
		Has Default: False

	Field: ItemOutputsParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x128
		Has Default: False

	Field: ItemOutputEntryPrefab
		Type: ItemGridSelectionEntry
		Offset in Defining Type: 0x130
		Has Default: False

	Field: ActivateKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x138
		Has Default: False

	Field: DeactivateKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x148
		Has Default: False

	Field: LKey_MissingBlacksmith
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x158
		Has Default: False

	Field: LKey_MissingLumberjack
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x168
		Has Default: False

	Field: LKey_MissingTailor
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x178
		Has Default: False

	Field: LKey_StatusRefining
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x188
		Has Default: False

	Field: LKey_StatusDeactivated
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x198
		Has Default: False

	Field: LKey_StatusNoInput
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: LKey_StatusNoValidInput
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1B8
		Has Default: False

	Field: LKey_StatusOutputFull
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1C8
		Has Default: False

	Field: LKey_StatusNoPower
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1D8
		Has Default: False

	Field: LKey_StatusDamaged
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1E8
		Has Default: False

	Field: LKey_Salvage
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1F8
		Has Default: False

	Field: LKey_Salvageable
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x208
		Has Default: False

	Method: IsHovered:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x00F287A0
		Ram Offset 0x180f293a0
		Virtual Method Slot: 65535

	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F28810
		Ram Offset 0x180f29410
		Virtual Method Slot: 4

	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F28660
		Ram Offset 0x180f29260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535

	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__38_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F12DB0
		Ram Offset 0x180f139b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.StationBonusEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.StationBonusEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__38_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F28BE0
		Ram Offset 0x180f297e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ItemGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ItemGridSelectionEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__38_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F28C90
		Ram Offset 0x180f29890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ItemGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ItemGridSelectionEntry/Data
			Default Value: 