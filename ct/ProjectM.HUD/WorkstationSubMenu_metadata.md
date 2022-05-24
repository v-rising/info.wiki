Type: ProjectM.UI.WorkstationSubMenu:
	Base Class: 
		ProjectM.UI.HUDMenu

	Interfaces:
		StunShared.UI.IInitializeableUI

	Nested Types:
		ProjectM.UI.WorkstationSubMenu/<>c

	Field: CastleFloorsLocalizationKeys
		Type: ProjectM.UI.CastleFloorsLocalizationKeys
		Offset in Defining Type: 0x70
		Has Default: False

	Field: FakeTooltip
		Type: ProjectM.UI.FakeTooltip
		Offset in Defining Type: 0x78
		Has Default: False

	Field: WorkstationName
		Type: LocalizedText
		Offset in Defining Type: 0x80
		Has Default: False

	Field: StationDescription
		Type: LocalizedText
		Offset in Defining Type: 0x88
		Has Default: False

	Field: TooltipAnchor
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x90
		Has Default: False

	Field: RecipesStatusText
		Type: LocalizedText
		Offset in Defining Type: 0x98
		Has Default: False

	Field: StationStatusText
		Type: LocalizedText
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: StatusTextNormalColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: StatusTextErrorColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: LKey_MissingRecipes
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: LKey_MissingKnowledge
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: LKey_MissingBlacksmith
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: LKey_MissingLumberjack
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: LKey_MissingTailor
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x108
		Has Default: False

	Field: LKey_StatusOutputFull
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x118
		Has Default: False

	Field: BonusesSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.StationBonusEntry,ProjectM.UI.StationBonusEntry/Data>
		Offset in Defining Type: 0x128
		Has Default: False

	Field: BonusesParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x130
		Has Default: False

	Field: BonusEntryPrefab
		Type: ProjectM.UI.StationBonusEntry
		Offset in Defining Type: 0x138
		Has Default: False

	Field: ControllerInputContexts
		Type: ProjectM.UI.InputContextsCollection
		Offset in Defining Type: 0x140
		Has Default: False

	Field: RecipesGridSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data>
		Offset in Defining Type: 0x148
		Has Default: False

	Field: RecipesParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x150
		Has Default: False

	Field: RecipeEntryPrefab
		Type: WorkstationRecipeGridSelectionEntry
		Offset in Defining Type: 0x158
		Has Default: False

	Field: ItemOutputGridSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x160
		Has Default: False

	Field: ItemOutputsParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x168
		Has Default: False

	Field: ItemOutputEntryPrefab
		Type: ItemGridSelectionEntry
		Offset in Defining Type: 0x170
		Has Default: False

	Field: LKey_StatusNotPowered
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x178
		Has Default: False

	Field: LKey_StatusDamaged
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x188
		Has Default: False

	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01A66510
		Ram Offset 0x181a67710
		Virtual Method Slot: 4

	Method: IsHovered:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x01A66490
		Ram Offset 0x181a67690
		Virtual Method Slot: 65535

	Method: IsAnySlotsHovered:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A66430
		Ram Offset 0x181a67630
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535

	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__27_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01A66910
		Ram Offset 0x181a67b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.StationBonusEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.StationBonusEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__27_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01A669D0
		Ram Offset 0x181a67bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: WorkstationRecipeGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: WorkstationRecipeGridSelectionEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__27_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01A66A70
		Ram Offset 0x181a67c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ItemGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ItemGridSelectionEntry/Data
			Default Value: 