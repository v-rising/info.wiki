Type: ProjectM.UI.PylonstationSubMenu:
	Base Class: 
		ProjectM.UI.HUDMenu

	Interfaces:
		StunShared.UI.IInitializeableUI

	Nested Types:
		ProjectM.UI.PylonstationSubMenu/<>c

	Field: FakeTooltip
		Type: ProjectM.UI.FakeTooltip
		Offset in Defining Type: 0x70
		Has Default: False

	Field: PenaltiesTooltip
		Type: ProjectM.UI.BloodFountainPenaltiesTooltip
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

	Field: TooltipAnchor_Upgrade
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x90
		Has Default: False

	Field: TooltipAnchor_Claim
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x98
		Has Default: False

	Field: TooltipAnchor_Destroy
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: UpgradeCastleWindow
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: BottomPanel
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: TopPanel
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: ControllerInputContexts
		Type: ProjectM.UI.InputContextsCollection
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: StationName
		Type: LocalizedText
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: StationDescription
		Type: LocalizedText
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: ServantsLimit
		Type: LocalizedText
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: EssenceLimit
		Type: LocalizedText
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: FoundationLimit
		Type: LocalizedText
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: StationLevel
		Type: LocalizedText
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: Durability
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: DurabilityValue
		Type: LocalizedText
		Offset in Defining Type: 0x100
		Has Default: False

	Field: UpgradeButton
		Type: ProjectM.UI.StunHovereableButton
		Offset in Defining Type: 0x108
		Has Default: False

	Field: EnemyPanel
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x110
		Has Default: False

	Field: ClaimPanel
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x118
		Has Default: False

	Field: DestroyPanel
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x120
		Has Default: False

	Field: TimePanel
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x128
		Has Default: False

	Field: Enemy_ClaimButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x130
		Has Default: False

	Field: Enemy_DestroyButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x138
		Has Default: False

	Field: Enemy_Level
		Type: LocalizedText
		Offset in Defining Type: 0x140
		Has Default: False

	Field: Enemy_ClaimDescText
		Type: LocalizedText
		Offset in Defining Type: 0x148
		Has Default: False

	Field: Enemy_ClaimWarningText
		Type: LocalizedText
		Offset in Defining Type: 0x150
		Has Default: False

	Field: Enemy_DestroyDescText
		Type: LocalizedText
		Offset in Defining Type: 0x158
		Has Default: False

	Field: Enemy_StationLevel
		Type: LocalizedText
		Offset in Defining Type: 0x160
		Has Default: False

	Field: Enemy_AboutText
		Type: LocalizedText
		Offset in Defining Type: 0x168
		Has Default: False

	Field: Enemy_ClaimLimitText
		Type: LocalizedText
		Offset in Defining Type: 0x170
		Has Default: False

	Field: Enemy_OnlyInDecayText
		Type: LocalizedText
		Offset in Defining Type: 0x178
		Has Default: False

	Field: Enemy_TimeText
		Type: LocalizedText
		Offset in Defining Type: 0x180
		Has Default: False

	Field: Enemy_WeektimeText
		Type: LocalizedText
		Offset in Defining Type: 0x188
		Has Default: False

	Field: Enemy_WeekendText
		Type: LocalizedText
		Offset in Defining Type: 0x190
		Has Default: False

	Field: Enemy_ServerSettingsText
		Type: LocalizedText
		Offset in Defining Type: 0x198
		Has Default: False

	Field: Enemy_FreeDestroy
		Type: LocalizedText
		Offset in Defining Type: 0x1A0
		Has Default: False

	Field: Enemy_FreeClaim
		Type: LocalizedText
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: Enemy_ServerSetting_NoPvP
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1B0
		Has Default: False

	Field: Enemy_ServerSetting_DuringHours
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1C0
		Has Default: False

	Field: Enemy_ServerSetting_OnlyDecay
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1D0
		Has Default: False

	Field: Enemy_ClaimEntries
		Type: ProjectM.UI.PylonstationShortMenuEntry[]
		Offset in Defining Type: 0x1E0
		Has Default: False

	Field: Enemy_DestroyEntries
		Type: ProjectM.UI.PylonstationShortMenuEntry[]
		Offset in Defining Type: 0x1E8
		Has Default: False

	Field: BonusEntries
		Type: ProjectM.UI.PylonstationMenuEntry[]
		Offset in Defining Type: 0x1F0
		Has Default: False

	Field: RefinementProgress
		Type: ProjectM.UI.CraftingProgress
		Offset in Defining Type: 0x1F8
		Has Default: False

	Field: ToggleButton_Active
		Type: UnityEngine.UI.Button
		Offset in Defining Type: 0x200
		Has Default: False

	Field: ToggleButton_Inactive
		Type: UnityEngine.UI.Button
		Offset in Defining Type: 0x208
		Has Default: False

	Field: PenaltyInfo
		Type: ProjectM.UI.StunHovereableButton
		Offset in Defining Type: 0x210
		Has Default: False

	Field: UpgradeInfo
		Type: ProjectM.UI.StunHovereableButton
		Offset in Defining Type: 0x218
		Has Default: False

	Field: ToggleButtonText
		Type: LocalizedText
		Offset in Defining Type: 0x220
		Has Default: False

	Field: StationStatusText
		Type: LocalizedText
		Offset in Defining Type: 0x228
		Has Default: False

	Field: BurnRate
		Type: LocalizedText
		Offset in Defining Type: 0x230
		Has Default: False

	Field: TimeRemaining
		Type: LocalizedText
		Offset in Defining Type: 0x238
		Has Default: False

	Field: TimeRemainingHeader
		Type: LocalizedText
		Offset in Defining Type: 0x240
		Has Default: False

	Field: ProcessingIcon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x248
		Has Default: False

	Field: BloodFountainActiveSprite
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x250
		Has Default: False

	Field: BloodFountainDisabledSprite
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x258
		Has Default: False

	Field: DecayWarning
		Type: LocalizedText
		Offset in Defining Type: 0x260
		Has Default: False

	Field: DecayIcon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x268
		Has Default: False

	Field: StatusTextNormalColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x270
		Has Default: False

	Field: StatusTextErrorColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x280
		Has Default: False

	Field: RequirementsMetColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x290
		Has Default: False

	Field: BonusesParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x2A0
		Has Default: False

	Field: BonusEntryPrefab
		Type: ProjectM.UI.StationBonusEntry
		Offset in Defining Type: 0x2A8
		Has Default: False

	Field: UpgradesSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<RefinementstationRecipeEntry,RefinementstationRecipeEntry/Data>
		Offset in Defining Type: 0x2B0
		Has Default: False

	Field: UpgradesParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x2B8
		Has Default: False

	Field: UpgradesEntries
		Type: ProjectM.UI.PylonstationShortMenuEntry[]
		Offset in Defining Type: 0x2C0
		Has Default: False

	Field: RecipesParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x2C8
		Has Default: False

	Field: RecipeEntryPrefab
		Type: RefinementstationRecipeEntry
		Offset in Defining Type: 0x2D0
		Has Default: False

	Field: InputInventorySelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x2D8
		Has Default: False

	Field: ItemInputsParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x2E0
		Has Default: False

	Field: isAllied
		Type: System.Boolean
		Offset in Defining Type: 0x2E8
		Has Default: False

	Field: ItemInputEntryPrefab
		Type: ItemGridSelectionEntry
		Offset in Defining Type: 0x2F0
		Has Default: False

	Field: ItemOutputsParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x2F8
		Has Default: False

	Field: ItemOutputEntryPrefab
		Type: ItemGridSelectionEntry
		Offset in Defining Type: 0x300
		Has Default: False

	Field: ActivateKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x308
		Has Default: False

	Field: DeactivateKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x318
		Has Default: False

	Field: MaxKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x328
		Has Default: False

	Field: Hour
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x338
		Has Default: False

	Field: LKey_MissingBlacksmith
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x348
		Has Default: False

	Field: LKey_MissingLumberjack
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x358
		Has Default: False

	Field: LKey_MissingTailor
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x368
		Has Default: False

	Field: LKey_StatusRefining
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x378
		Has Default: False

	Field: LKey_StatusDeactivated
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x388
		Has Default: False

	Field: LKey_StatusNoInput
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x398
		Has Default: False

	Field: LKey_StatusOutputFull
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x3A8
		Has Default: False

	Field: LKey_UpgradeTooltipName
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x3B8
		Has Default: False

	Field: LKey_UpgradeTooltipInfo
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x3C8
		Has Default: False

	Field: LKey_Processing
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x3D8
		Has Default: False

	Field: LKey_UnderSiege
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x3E8
		Has Default: False

	Field: LKey_Decay
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x3F8
		Has Default: False

	Field: LKey_Attacked
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x408
		Has Default: False

	Method: IsHovered:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x00F90470
		Ram Offset 0x180f91070
		Virtual Method Slot: 65535

	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F904D0
		Ram Offset 0x180f910d0
		Virtual Method Slot: 4

	Method: SetAllied:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F904C0
		Ram Offset 0x180f910c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: GetAllied:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00F90460
		Ram Offset 0x180f91060
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F90810
		Ram Offset 0x180f91410
		Virtual Method Slot: 65535

	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__95_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F90760
		Ram Offset 0x180f91360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ItemGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ItemGridSelectionEntry/Data
			Default Value: 