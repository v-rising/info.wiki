Type: ProjectM.UI.ServantMissionSubMenu:
	Base Class: 
		ProjectM.UI.HUDMenu

	Interfaces:
		StunShared.UI.IInitializeableUI

	Nested Types:
		ProjectM.UI.ServantMissionSubMenu/<>c__DisplayClass55_0
		ProjectM.UI.ServantMissionSubMenu/<>c

	Field: <CurrentMapZoneDataEntity>k__BackingField
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x70
		Has Default: False

	Field: InteractBuff
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x78
		Has Default: False

	Field: FakeTooltip
		Type: ProjectM.UI.FakeTooltip
		Offset in Defining Type: 0x80
		Has Default: False

	Field: TooltipAnchor
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x88
		Has Default: False

	Field: TooltipAnchor_Servants
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x90
		Has Default: False

	Field: ControllerInputContexts
		Type: ProjectM.UI.InputContextsCollection
		Offset in Defining Type: 0x98
		Has Default: False

	Field: Parent_Main
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: ExitButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: SendButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: Motion2DInOut
		Type: StunShared.UI.Motion2DInOut
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: Text_MissionName
		Type: LocalizedText
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: Text_MissionDesc
		Type: LocalizedText
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: Text_MissionDifficulty
		Type: LocalizedText
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: Image_MissionImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: Prefab_MissionPerkEntry
		Type: MissionPerkEntry
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: Grid_MissionPerk
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: MissionPerkGroup
		Type: ProjectM.UI.GridSelectionGroup`2<MissionPerkEntry,MissionPerkEntry/Data>
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: Prefab_MissionServantEntry
		Type: MissionServantEntry
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: Grid_MissionServantEntry
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x100
		Has Default: False

	Field: MissionAssignedServantGroup
		Type: ProjectM.UI.GridSelectionGroup`2<MissionServantEntry,MissionServantEntry/Data>
		Offset in Defining Type: 0x108
		Has Default: False

	Field: Parent_MissionLength_ToBeSent
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x110
		Has Default: False

	Field: Text_CurrentMissionLength
		Type: LocalizedText
		Offset in Defining Type: 0x118
		Has Default: False

	Field: Text_CurrentInjuredChance
		Type: LocalizedText
		Offset in Defining Type: 0x120
		Has Default: False

	Field: Text_RaidStability
		Type: LocalizedText
		Offset in Defining Type: 0x128
		Has Default: False

	Field: Sider_MissionLength
		Type: UnityEngine.UI.Slider
		Offset in Defining Type: 0x130
		Has Default: False

	Field: Slider_Easy
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x138
		Has Default: False

	Field: Slider_Hard
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x140
		Has Default: False

	Field: LKey_RaidReckless
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x148
		Has Default: False

	Field: LKey_RaidPrepared
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x158
		Has Default: False

	Field: LKey_RaidNormal
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x168
		Has Default: False

	Field: LKey_DontStack
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x178
		Has Default: False

	Field: Parent_MissionLength_Active
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x188
		Has Default: False

	Field: Text_NoSelectedServants
		Type: LocalizedText
		Offset in Defining Type: 0x190
		Has Default: False

	Field: Image_MissionProgressRemaining
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x198
		Has Default: False

	Field: Text_MissionTimeRemaning
		Type: LocalizedText
		Offset in Defining Type: 0x1A0
		Has Default: False

	Field: Prefab_MissionLootResultEntry
		Type: MissionLootResultEntry
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: Grid_MissionLootResultEntry
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x1B0
		Has Default: False

	Field: MissionLootResultGroup
		Type: ProjectM.UI.GridSelectionGroup`2<MissionLootResultEntry,MissionLootResultEntry/Data>
		Offset in Defining Type: 0x1B8
		Has Default: False

	Field: Parent_SelectServant
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x1C0
		Has Default: False

	Field: Grid_SelectServant
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x1C8
		Has Default: False

	Field: Prefab_AllServantEntry
		Type: ServantSelectEntry
		Offset in Defining Type: 0x1D0
		Has Default: False

	Field: ListOfAllServantsGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ServantSelectEntry,ServantSelectEntry/Data>
		Offset in Defining Type: 0x1D8
		Has Default: False

	Field: SelectButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x1E0
		Has Default: False

	Field: CancelButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x1E8
		Has Default: False

	Field: MapZoneColor_Active
		Type: UnityEngine.Color
		Offset in Defining Type: 0x1F0
		Has Default: False

	Field: MapZoneColor_Selected
		Type: UnityEngine.Color
		Offset in Defining Type: 0x200
		Has Default: False

	Field: MapZoneColor_Normal
		Type: UnityEngine.Color
		Offset in Defining Type: 0x210
		Has Default: False

	Field: UiSoundMapping
		Type: ProjectM.UISoundMapping
		Offset in Defining Type: 0x220
		Has Default: False

	Field: SelectedMissionServantIndex
		Type: System.Int32
		Offset in Defining Type: 0x228
		Has Default: False

	Field: AssignedServantRemoveButtonClicked
		Type: System.Action`1<System.Int32>
		Offset in Defining Type: 0x230
		Has Default: False

	Field: GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x238
		Has Default: False

	Field: ShowPanel
		Type: System.Boolean
		Offset in Defining Type: 0x240
		Has Default: False

	Method: get_CurrentMapZoneDataEntity:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x00C71E50
		Ram Offset 0x180c73050
		Virtual Method Slot: 65535

	Method: set_CurrentMapZoneDataEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02383630
		Ram Offset 0x182384830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Entities.Entity
			Default Value: 
	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02382CA0
		Ram Offset 0x182383ea0
		Virtual Method Slot: 4

	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02382960
		Ram Offset 0x182383b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: IsHovered:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x02382B10
		Ram Offset 0x182383d10
		Virtual Method Slot: 65535

	Method: Close:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02382940
		Ram Offset 0x182383b40
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02383600
		Ram Offset 0x182384800
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535

	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__55_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02383250
		Ram Offset 0x182384450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: MissionPerkEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: MissionPerkEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__55_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023832D0
		Ram Offset 0x1823844d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: MissionServantEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: MissionServantEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__55_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02383360
		Ram Offset 0x182384560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: MissionServantEntry
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__55_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02383460
		Ram Offset 0x182384660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: MissionLootResultEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: MissionLootResultEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__55_4:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023834E0
		Ram Offset 0x1823846e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ServantSelectEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ServantSelectEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__55_6:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02383570
		Ram Offset 0x182384770
		Virtual Method Slot: 65535
