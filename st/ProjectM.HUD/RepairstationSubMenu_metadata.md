Type: ProjectM.UI.RepairstationSubMenu:
	Base Class: 
		ProjectM.UI.HUDMenu

	Interfaces:
		StunShared.UI.IInitializeableUI

	Nested Types:
		ProjectM.UI.RepairstationSubMenu/<>c

	Field: FakeTooltip
		Type: ProjectM.UI.FakeTooltip
		Offset in Defining Type: 0x70
		Has Default: False

	Field: TooltipAnchor
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x78
		Has Default: False

	Field: WorkstationName
		Type: LocalizedText
		Offset in Defining Type: 0x80
		Has Default: False

	Field: ControllerInputContexts
		Type: ProjectM.UI.InputContextsCollection
		Offset in Defining Type: 0x88
		Has Default: False

	Field: RequirementsGridSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.RequirementEntry,ProjectM.UI.RequirementEntry/Data>
		Offset in Defining Type: 0x90
		Has Default: False

	Field: RequirementsParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x98
		Has Default: False

	Field: RequirementEntryPrefab
		Type: ProjectM.UI.RequirementEntry
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: ItemGridSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: ItemsParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: ItemEntryPrefab
		Type: ItemGridSelectionEntry
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: InfoImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: InfoText
		Type: LocalizedText
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: RestoreButton
		Type: UnityEngine.UI.Button
		Offset in Defining Type: 0xD0
		Has Default: False

	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F15E30
		Ram Offset 0x180f16a30
		Virtual Method Slot: 4

	Method: IsHovered:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x00F15DB0
		Ram Offset 0x180f169b0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535

	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__13_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F16170
		Ram Offset 0x180f16d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.RequirementEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.RequirementEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__13_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F161F0
		Ram Offset 0x180f16df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ItemGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ItemGridSelectionEntry/Data
			Default Value: 