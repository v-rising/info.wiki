Type: ProjectM.UI.UnitSpawnerstationSubMenu:
	Base Class: 
		ProjectM.UI.HUDMenu

	Interfaces:
		StunShared.UI.IInitializeableUI

	Nested Types:
		ProjectM.UI.UnitSpawnerstationSubMenu/<>c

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

	Field: ControllerInputContexts
		Type: ProjectM.UI.InputContextsCollection
		Offset in Defining Type: 0x88
		Has Default: False

	Field: StationName
		Type: LocalizedText
		Offset in Defining Type: 0x90
		Has Default: False

	Field: StationDescription
		Type: LocalizedText
		Offset in Defining Type: 0x98
		Has Default: False

	Field: RefinementProgress
		Type: ProjectM.UI.CraftingProgress
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: ToggleButton
		Type: UnityEngine.UI.Button
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: ToggleButtonText
		Type: LocalizedText
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: BonusesSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.StationBonusEntry,ProjectM.UI.StationBonusEntry/Data>
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: BonusesParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: BonusEntryPrefab
		Type: ProjectM.UI.StationBonusEntry
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: RecipesSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<RefinementstationRecipeEntry,RefinementstationRecipeEntry/Data>
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: RecipesParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: RecipeEntryPrefab
		Type: RefinementstationRecipeEntry
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: InputInventorySelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: OutputInventorySelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: ItemInputsParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: ItemInputEntryPrefab
		Type: ItemGridSelectionEntry
		Offset in Defining Type: 0x100
		Has Default: False

	Field: ItemOutputsParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x108
		Has Default: False

	Field: ItemOutputEntryPrefab
		Type: ItemGridSelectionEntry
		Offset in Defining Type: 0x110
		Has Default: False

	Field: ActivateKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x118
		Has Default: False

	Field: DeactivateKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x128
		Has Default: False

	Field: LKey_MissingBlacksmith
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x138
		Has Default: False

	Field: LKey_MissingLumberjack
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x148
		Has Default: False

	Field: LKey_MissingTailor
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x158
		Has Default: False

	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027CE370
		Ram Offset 0x1827cf570
		Virtual Method Slot: 4

	Method: IsHovered:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x027CE2E0
		Ram Offset 0x1827cf4e0
		Virtual Method Slot: 65535

	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027CE0F0
		Ram Offset 0x1827cf2f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: TryGetHoveredRecipeEntryItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027CE800
		Ram Offset 0x1827cfa00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hoveredRecipeEntry
			Type: RefinementstationRecipeEntry
			Default Value: 
		Parameter 1:
			Name: hoveredItemGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535

	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__26_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027CE940
		Ram Offset 0x1827cfb40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.StationBonusEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.StationBonusEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__26_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027CEA00
		Ram Offset 0x1827cfc00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: RefinementstationRecipeEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: RefinementstationRecipeEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__26_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023FCA00
		Ram Offset 0x1823fdc00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ItemGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ItemGridSelectionEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__26_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023FCAB0
		Ram Offset 0x1823fdcb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ItemGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ItemGridSelectionEntry/Data
			Default Value: 