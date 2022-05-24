Type: ProjectM.UI.PrisonSubMenu:
	Base Class: 
		ProjectM.UI.HUDMenu

	Interfaces:
		StunShared.UI.IInitializeableUI

	Nested Types:
		ProjectM.UI.PrisonSubMenu/<>c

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

	Field: PrefabGUID_PrisonInteractBuff
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x90
		Has Default: False

	Field: StationStatusText
		Type: LocalizedText
		Offset in Defining Type: 0x98
		Has Default: False

	Field: StatusTextErrorColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: Parent_FullCell
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: Label_PrisonerName
		Type: LocalizedText
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: Label_PrisonerBlood
		Type: LocalizedText
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: Label_PrisonerTorture
		Type: LocalizedText
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: Image_Prisoner_BloodType
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: Image_Prisoner_Health
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: Image_Prisoner_RecentDamage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: Image_Prisoner_Shield
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: Button_Kill
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: Button_Charm
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: Parent_EmptyCell
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x100
		Has Default: False

	Field: Label_ImprisonInfo
		Type: LocalizedText
		Offset in Defining Type: 0x108
		Has Default: False

	Field: Button_Imprison
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x110
		Has Default: False

	Field: ControllerInputContexts
		Type: ProjectM.UI.InputContextsCollection
		Offset in Defining Type: 0x118
		Has Default: False

	Field: StationName
		Type: LocalizedText
		Offset in Defining Type: 0x120
		Has Default: False

	Field: StationDescription
		Type: LocalizedText
		Offset in Defining Type: 0x128
		Has Default: False

	Field: BonusesSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.StationBonusEntry,ProjectM.UI.StationBonusEntry/Data>
		Offset in Defining Type: 0x130
		Has Default: False

	Field: BonusesParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x138
		Has Default: False

	Field: BonusEntryPrefab
		Type: ProjectM.UI.StationBonusEntry
		Offset in Defining Type: 0x140
		Has Default: False

	Field: TortureInfoHovered
		Type: GridSelectionEntry
		Offset in Defining Type: 0x148
		Has Default: False

	Field: RecipesGridSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data>
		Offset in Defining Type: 0x150
		Has Default: False

	Field: RecipesParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x158
		Has Default: False

	Field: RecipeEntryPrefab
		Type: WorkstationRecipeGridSelectionEntry
		Offset in Defining Type: 0x160
		Has Default: False

	Field: ItemOutputGridSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x168
		Has Default: False

	Field: ItemOutputsParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x170
		Has Default: False

	Field: ItemOutputEntryPrefab
		Type: ItemGridSelectionEntry
		Offset in Defining Type: 0x178
		Has Default: False

	Field: LKey_StatusRefining
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x180
		Has Default: False

	Field: LKey_StatusDeactivated
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x190
		Has Default: False

	Field: LKey_StatusNoInput
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1A0
		Has Default: False

	Field: LKey_StatusOutputFull
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1B0
		Has Default: False

	Field: LKey_StatusNoPower
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1C0
		Has Default: False

	Field: LKey_StatusDamaged
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1D0
		Has Default: False

	Field: LKey_TortureInfo
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1E0
		Has Default: False

	Field: LKey_TortureHeader
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1F0
		Has Default: False

	Field: LKey_Imprison_NoUnit
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x200
		Has Default: False

	Field: LKey_Imprison_Unit
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x210
		Has Default: False

	Field: TortureSprite
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x220
		Has Default: False

	Method: IsHovered:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x00F8B320
		Ram Offset 0x180f8bf20
		Virtual Method Slot: 65535

	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F8B370
		Ram Offset 0x180f8bf70
		Virtual Method Slot: 4

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535

	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__45_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F8B770
		Ram Offset 0x180f8c370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.StationBonusEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.StationBonusEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__45_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F8B830
		Ram Offset 0x180f8c430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: WorkstationRecipeGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: WorkstationRecipeGridSelectionEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__45_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F8B8D0
		Ram Offset 0x180f8c4d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ItemGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ItemGridSelectionEntry/Data
			Default Value: 