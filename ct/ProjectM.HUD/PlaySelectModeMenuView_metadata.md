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
		File Offset 0x0277CDB0
		Ram Offset 0x18277dfb0
		Virtual Method Slot: 65535

	Method: SetStuff:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277D600
		Ram Offset 0x18277e800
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
		File Offset 0x0277DA10
		Ram Offset 0x18277ec10
		Virtual Method Slot: 65535

	Method: SetGameMode:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277D3E0
		Ram Offset 0x18277e5e0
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
		File Offset 0x0277D2D0
		Ram Offset 0x18277e4d0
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
		File Offset 0x0277D0C0
		Ram Offset 0x18277e2c0
		Virtual Method Slot: 65535

	Method: GotoNextMenu:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277D200
		Ram Offset 0x18277e400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: selectedMode
			Type: ProjectM.GameModeSelectionFlow
			Default Value: 
	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277D8A0
		Ram Offset 0x18277eaa0
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277D2A0
		Ram Offset 0x18277e4a0
		Virtual Method Slot: 65535

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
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
		File Offset 0x0277D270
		Ram Offset 0x18277e470
		Virtual Method Slot: 5

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: GoBack:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E010B0
		Ram Offset 0x181e022b0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535

	Method: <Awake>b__32_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277D920
		Ram Offset 0x18277eb20
		Virtual Method Slot: 65535

	Method: <Awake>b__32_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277D950
		Ram Offset 0x18277eb50
		Virtual Method Slot: 65535

	Method: <Awake>b__32_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277D980
		Ram Offset 0x18277eb80
		Virtual Method Slot: 65535

	Method: <Awake>b__32_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277D9B0
		Ram Offset 0x18277ebb0
		Virtual Method Slot: 65535

	Method: <Awake>b__32_4:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277D9E0
		Ram Offset 0x18277ebe0
		Virtual Method Slot: 65535
