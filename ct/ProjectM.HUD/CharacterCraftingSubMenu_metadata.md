Type: ProjectM.UI.CharacterCraftingSubMenu:
	Base Class: 
		ProjectM.UI.HUDMenu

	Interfaces:
		StunShared.UI.IInitializeableUI

	Nested Types:
		ProjectM.UI.CharacterCraftingSubMenu/<>c

	Field: FakeTooltip
		Type: ProjectM.UI.FakeTooltip
		Offset in Defining Type: 0x70
		Has Default: False

	Field: LKey_MissingKnowledge
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x78
		Has Default: False

	Field: TooltipAnchor
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x88
		Has Default: False

	Field: ControllerInputContexts
		Type: ProjectM.UI.InputContextsCollection
		Offset in Defining Type: 0x90
		Has Default: False

	Field: RecipesGridSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data>
		Offset in Defining Type: 0x98
		Has Default: False

	Field: RecipesParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: RecipeEntryPrefab
		Type: WorkstationRecipeGridSelectionEntry
		Offset in Defining Type: 0xA8
		Has Default: False

	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02703520
		Ram Offset 0x182704720
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535

	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__7_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027037B0
		Ram Offset 0x1827049b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: WorkstationRecipeGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: WorkstationRecipeGridSelectionEntry/Data
			Default Value: 