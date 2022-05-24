Type: ProjectM.UI.AltarstationSubMenu:
	Base Class: 
		ProjectM.UI.HUDMenu

	Interfaces:
		StunShared.UI.IInitializeableUI

	Nested Types:
		ProjectM.UI.AltarstationSubMenu/<>c

	Field: CastleFloorsLocalizationKeys
		Type: ProjectM.UI.CastleFloorsLocalizationKeys
		Offset in Defining Type: 0x70
		Has Default: False

	Field: FakeTooltip
		Type: ProjectM.UI.FakeTooltip
		Offset in Defining Type: 0x78
		Has Default: False

	Field: AbilityTooltip
		Type: ProjectM.UI.AbilityTooltip
		Offset in Defining Type: 0x80
		Has Default: False

	Field: WorkstationName
		Type: LocalizedText
		Offset in Defining Type: 0x88
		Has Default: False

	Field: Desc
		Type: LocalizedText
		Offset in Defining Type: 0x90
		Has Default: False

	Field: BackgroundImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x98
		Has Default: False

	Field: ControllerInputContexts
		Type: ProjectM.UI.InputContextsCollection
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: RequirementsGridSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.RequirementEntry,ProjectM.UI.RequirementEntry/Data>
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: RequirementsParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: RequirementEntryPrefab
		Type: ProjectM.UI.RequirementEntry
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: BonusesSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.StationBonusEntry,ProjectM.UI.StationBonusEntry/Data>
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: BonusesParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: BonusEntryPrefab
		Type: ProjectM.UI.StationBonusEntry
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: AbilitiesSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<AltarstationAbilityEntry,AltarstationAbilityEntry/Data>
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: AbilitiesParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: AbilityEntryPrefab
		Type: AltarstationAbilityEntry
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: ItemGridSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: ItemsParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: ItemEntryPrefab
		Type: ItemGridSelectionEntry
		Offset in Defining Type: 0x100
		Has Default: False

	Field: AltarButton
		Type: UnityEngine.UI.Button
		Offset in Defining Type: 0x108
		Has Default: False

	Field: AlreadyHavePower
		Type: LocalizedText
		Offset in Defining Type: 0x110
		Has Default: False

	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0255C5C0
		Ram Offset 0x18255d7c0
		Virtual Method Slot: 4

	Method: IsHovered:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0255C520
		Ram Offset 0x18255d720
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535

	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__21_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0255CA80
		Ram Offset 0x18255dc80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.StationBonusEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.StationBonusEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__21_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0255CB40
		Ram Offset 0x18255dd40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.RequirementEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.RequirementEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__21_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0255CBC0
		Ram Offset 0x18255ddc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: AltarstationAbilityEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: AltarstationAbilityEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__21_3:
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