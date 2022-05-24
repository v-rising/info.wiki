Type: ProjectM.UI.PlaySelectModeMenuView:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.IInputContext

	Field: GameModePVE_Button
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x18
		Has Default: False

	Field: GameModePVP_Button
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x20
		Has Default: False

	Field: GameModeFullLootPVP_Button
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x28
		Has Default: False

	Field: GameModeSoloPVP_Button
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x30
		Has Default: False

	Field: GameModeDuoPVP_Button
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ClanSize1Button
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x40
		Has Default: False

	Field: ClanSize2Button
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x48
		Has Default: False

	Field: ClanSize4Button
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x50
		Has Default: False

	Field: BackButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x58
		Has Default: False

	Field: FindServersButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x60
		Has Default: False

	Field: GameModeHeaderText
		Type: LocalizedText
		Offset in Defining Type: 0x68
		Has Default: False

	Field: GameModeDescriptionText
		Type: LocalizedText
		Offset in Defining Type: 0x70
		Has Default: False

	Field: ClanSizeText
		Type: LocalizedText
		Offset in Defining Type: 0x78
		Has Default: False

	Field: LK_GameMode_PvE_Header
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x80
		Has Default: False

	Field: LK_GameMode_PvP_Header
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x90
		Has Default: False

	Field: LK_GameMode_FullLootPvp_Header
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: LK_GameMode_SoloPvP_Header
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: LK_GameMode_DuoPvP_Header
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: LK_GameMode_PvE
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: LK_GameMode_PvP
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: LK_GameMode_FullLootPvp
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: LK_GameMode_SoloPvP
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x100
		Has Default: False

	Field: LK_GameMode_DuoPvP
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x110
		Has Default: False

	Field: LK_ClanSize_PvP
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x120
		Has Default: False

	Field: LK_ClanSize_PvE
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x130
		Has Default: False

	Field: LK_ClanSize_PvPlus
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x140
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x150
		Has Default: False

	Field: _SelectedGameModeButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x158
		Has Default: False

	Field: _SelectedClanSizeButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x160
		Has Default: False

	Field: _SelectedGameMode
		Type: System.Nullable`1<ProjectM.GameModeSelectionFlow>
		Offset in Defining Type: 0x168
		Has Default: False

	Field: _SelectedGameMode2
		Type: System.Nullable`1<ProjectM.GameModeSelectionFlow2>
		Offset in Defining Type: 0x16A
		Has Default: False

	Field: _SelectedClanSize
		Type: System.Nullable`1<ProjectM.UI.ClanSizeFilterSetting>
		Offset in Defining Type: 0x16C
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F803E0
		Ram Offset 0x180f80fe0
		Virtual Method Slot: 65535

	Method: SetStuff:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F80C30
		Ram Offset 0x180f81830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: button
			Type: ProjectM.UI.SimpleStunButton
			Default Value: 
		Parameter 1:
			Name: gameMode
			Type: ProjectM.GameModeSelectionFlow2
			Default Value: 
		Parameter 2:
			Name: clanSize
			Type: ProjectM.UI.ClanSizeFilterSetting
			Default Value: 
	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F81040
		Ram Offset 0x180f81c40
		Virtual Method Slot: 65535

	Method: SetGameMode:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F80A10
		Ram Offset 0x180f81610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: button
			Type: ProjectM.UI.SimpleStunButton
			Default Value: 
		Parameter 1:
			Name: mode
			Type: ProjectM.GameModeSelectionFlow
			Default Value: 
	Method: SetClanSize:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F80900
		Ram Offset 0x180f81500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: button
			Type: ProjectM.UI.SimpleStunButton
			Default Value: 
		Parameter 1:
			Name: clanSize
			Type: ProjectM.UI.ClanSizeFilterSetting
			Default Value: 
	Method: FindServersButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F806F0
		Ram Offset 0x180f812f0
		Virtual Method Slot: 65535

	Method: GotoNextMenu:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F80830
		Ram Offset 0x180f81430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: selectedMode
			Type: ProjectM.GameModeSelectionFlow
			Default Value: 
	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F80ED0
		Ram Offset 0x180f81ad0
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F808D0
		Ram Offset 0x180f814d0
		Virtual Method Slot: 65535

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 4

		Parameter 0:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 1:
			Name: keyFlags
			Type: ProjectM.InputFlag
			Default Value: 
		Parameter 2:
			Name: analogFlags
			Type: ProjectM.AnalogInput
			Default Value: 
	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F808A0
		Ram Offset 0x180f814a0
		Virtual Method Slot: 5

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: GoBack:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00824BF0
		Ram Offset 0x1808257f0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535

	Method: <Awake>b__32_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F80F50
		Ram Offset 0x180f81b50
		Virtual Method Slot: 65535

	Method: <Awake>b__32_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F80F80
		Ram Offset 0x180f81b80
		Virtual Method Slot: 65535

	Method: <Awake>b__32_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F80FB0
		Ram Offset 0x180f81bb0
		Virtual Method Slot: 65535

	Method: <Awake>b__32_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F80FE0
		Ram Offset 0x180f81be0
		Virtual Method Slot: 65535

	Method: <Awake>b__32_4:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F81010
		Ram Offset 0x180f81c10
		Virtual Method Slot: 65535
