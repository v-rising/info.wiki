Type: ProjectM.UI.BloodAltarSubMenu:
	Base Class: 
		ProjectM.UI.HUDMenu

	Interfaces:
		StunShared.UI.IInitializeableUI

	Nested Types:
		ProjectM.UI.BloodAltarSubMenu/<>c

	Field: FakeTooltip
		Type: ProjectM.UI.FakeTooltip
		Offset in Defining Type: 0x70
		Has Default: False

	Field: ControllerInputContexts
		Type: ProjectM.UI.InputContextsCollection
		Offset in Defining Type: 0x78
		Has Default: False

	Field: HuntGridSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<BloodAltarHuntEntry,BloodAltarHuntEntry/Data>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: HuntParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x88
		Has Default: False

	Field: HuntPrefab
		Type: BloodAltarHuntEntry
		Offset in Defining Type: 0x90
		Has Default: False

	Field: MenuHeader
		Type: LocalizedText
		Offset in Defining Type: 0x98
		Has Default: False

	Field: Header
		Type: LocalizedText
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: Desc
		Type: LocalizedText
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: Icon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: Button
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: ButtonText
		Type: LocalizedText
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: UnlockPowersSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ResearchEntry,ResearchEntry/Data>
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: UnlockRecipesSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ResearchEntry,ResearchEntry/Data>
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: UnlockBlueprintsSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ResearchEntry,ResearchEntry/Data>
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: RewardsRoot
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: UnlockPowersParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: UnlockPowersRoot
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: UnlockRecipesParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: UnlockRecipesRoot
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x100
		Has Default: False

	Field: UnlockBlueprintsParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x108
		Has Default: False

	Field: UnlockBlueprintsRoot
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x110
		Has Default: False

	Field: UnlockPrefab
		Type: ResearchEntry
		Offset in Defining Type: 0x118
		Has Default: False

	Field: Spite_Passive
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x120
		Has Default: False

	Field: LKey_Header_BloodAltar
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x128
		Has Default: False

	Field: LKey_Header_VBlood
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x138
		Has Default: False

	Field: LKey_Normal
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x148
		Has Default: False

	Field: LKey_Sharable
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x158
		Has Default: False

	Field: LKey_Tracked
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x168
		Has Default: False

	Field: LKey_Claimable
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x178
		Has Default: False

	Field: LKey_Unlocked
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x188
		Has Default: False

	Field: LKey_UnknownHeader
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x198
		Has Default: False

	Field: LKey_UnknownDesc
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: LKey_ItemText
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1B8
		Has Default: False

	Field: _SelectedHunt
		Type: BloodAltarHuntEntry
		Offset in Defining Type: 0x1C8
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x1D0
		Has Default: False

	Field: UnknownAbilityIcon
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x1D8
		Has Default: False

	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00732F00
		Ram Offset 0x180733b00
		Virtual Method Slot: 4

	Method: IsHovered:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x00732DA0
		Ram Offset 0x1807339a0
		Virtual Method Slot: 65535

	Method: SelectedHunt:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00732EF0
		Ram Offset 0x180733af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: BloodAltarHuntEntry
			Default Value: 
	Method: IsSelected:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x00732E40
		Ram Offset 0x180733a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bloodHuntTarget
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: HasSelectedHunt:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x00732D20
		Ram Offset 0x180733920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: BloodAltarHuntEntry
			Default Value: 
	Method: GetButtonText:
		Accessibility: Assembly
		Return Type: StunLocalization.LocalizationKey
		File Offset 0x00732CB0
		Ram Offset 0x1807338b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: huntStatus
			Type: HuntStatus
			Default Value: 
	Method: TrySetGameDataReference:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00733360
		Ram Offset 0x180733f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535

	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__36_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00733380
		Ram Offset 0x180733f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: BloodAltarHuntEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: BloodAltarHuntEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__36_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00733410
		Ram Offset 0x180734010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ResearchEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ResearchEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__36_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x007334D0
		Ram Offset 0x1807340d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ResearchEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ResearchEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__36_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00733590
		Ram Offset 0x180734190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ResearchEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ResearchEntry/Data
			Default Value: 