Type: ProjectM.UI.PlayHostMenuView:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.PlayHostMenuView/InitData
		ProjectM.UI.PlayHostMenuView/ViewState
		ProjectM.UI.PlayHostMenuView/HostMode
		ProjectM.UI.PlayHostMenuView/SunUpDown
		ProjectM.UI.PlayHostMenuView/DayLength
		ProjectM.UI.PlayHostMenuView/<>c
		ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_0
		ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_1
		ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_2
		ProjectM.UI.PlayHostMenuView/<>c__DisplayClass118_3
		ProjectM.UI.PlayHostMenuView/<>c__DisplayClass134_0
		ProjectM.UI.PlayHostMenuView/<>c__DisplayClass135_0
		ProjectM.UI.PlayHostMenuView/<>c__DisplayClass136_0
		ProjectM.UI.PlayHostMenuView/<>c__DisplayClass137_0
		ProjectM.UI.PlayHostMenuView/<>c__DisplayClass139_0

	Static Field: PRESET_FOLDER
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: ServerSettingsPresets

	Static Field: DEFAULT_PVE_PRESET_FILENAME
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: StandardPvE.json

	Static Field: DEFAULT_PVP_PRESET_FILENAME
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: StandardPvP.json

	Static Field: MAX_PLAYERS_MIN
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Static Field: MAX_PLAYERS_MAX
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 60

	Static Field: MAX_PLAYERS_DEFAULT
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 40

	Static Field: MAX_PLAYERS_INIT
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 40

	Static Field: MAX_PLAYERS_INIT_KEY
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: ServerHostMaxUsers

	Field: MenuCollection
		Type: ProjectM.UI.MenuCollection
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ViewHeaderText
		Type: LocalizedText
		Offset in Defining Type: 0x20
		Has Default: False

	Field: HostSelectNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x28
		Has Default: False

	Field: HostSavedNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x30
		Has Default: False

	Field: HostNewNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x38
		Has Default: False

	Field: AdvancedSettingsNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x40
		Has Default: False

	Field: SelectHostInGameServerButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x48
		Has Default: False

	Field: SelectHostDedicatedServerButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x50
		Has Default: False

	Field: SelectRentServerButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x58
		Has Default: False

	Field: HostSelectBackButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x60
		Has Default: False

	Field: SaveListNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x68
		Has Default: False

	Field: SaveEntryPrefab
		Type: ProjectM.UI.SaveListEntryComponent
		Offset in Defining Type: 0x70
		Has Default: False

	Field: SaveListGroup
		Type: UnityEngine.UI.VerticalLayoutGroup
		Offset in Defining Type: 0x78
		Has Default: False

	Field: NoSavedServersMessage
		Type: LocalizedText
		Offset in Defining Type: 0x80
		Has Default: False

	Field: BackToMainMenuButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x88
		Has Default: False

	Field: StartNewServerButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x90
		Has Default: False

	Field: HostSavedButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x98
		Has Default: False

	Field: HostNewBackButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: HostNewButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: ServerNameInputField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: ServerDescriptionInputField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: MaxUsersInputField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: PasswordInputField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: GameModeSelector
		Type: ProjectM.UI.CustomGameSettings_Selector
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: GameModeSelectButton_PvE
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: GameModeSelectButton_PvP
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: HostNewOpenLoadPresetPopupButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: MaxUsersSlider
		Type: ProjectM.UI.CustomGameSettings_Slider
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: OnlyLocalPlayCheckbox
		Type: ProjectM.UI.CustomGameSettings_Checkbox
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: ClanSizeSlider
		Type: ProjectM.UI.CustomGameSettings_Slider
		Offset in Defining Type: 0x100
		Has Default: False

	Field: MatchingGameModeText
		Type: LocalizedText
		Offset in Defining Type: 0x108
		Has Default: False

	Field: BackToHostNewButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x110
		Has Default: False

	Field: OpenSavePresetPopupButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x118
		Has Default: False

	Field: OpenLoadPresetPopupButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x120
		Has Default: False

	Field: SaveSettingsButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x128
		Has Default: False

	Field: OpenAdvancedOptionsButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x130
		Has Default: False

	Field: CloseAdvancedOptionsButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x138
		Has Default: False

	Field: AdvancedSettingsPopupNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x140
		Has Default: False

	Field: SavePresetPopupNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x148
		Has Default: False

	Field: LoadPresetPopupNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x150
		Has Default: False

	Field: UnsavedChangesPopupNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x158
		Has Default: False

	Field: PresetNameInputField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x160
		Has Default: False

	Field: PresetDescriptionInputField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x168
		Has Default: False

	Field: CancelSavePresetButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x170
		Has Default: False

	Field: SavePresetButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x178
		Has Default: False

	Field: CancelLoadPresetButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x180
		Has Default: False

	Field: LoadPresetButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x188
		Has Default: False

	Field: LoadPresetsScrollRect
		Type: UnityEngine.UI.ScrollRect
		Offset in Defining Type: 0x190
		Has Default: False

	Field: LoadPresetListNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x198
		Has Default: False

	Field: PresetEntryPrefab
		Type: ProjectM.UI.SavedServerSettingsPresetEntry
		Offset in Defining Type: 0x1A0
		Has Default: False

	Field: PresetName
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: PresetDescription
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x1B0
		Has Default: False

	Field: NoPresetSelectedText
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x1B8
		Has Default: False

	Field: DeletePresetSubPopupNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x1C0
		Has Default: False

	Field: DeletePresetName
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x1C8
		Has Default: False

	Field: CancelDeletePresetButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x1D0
		Has Default: False

	Field: DeletePresetButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x1D8
		Has Default: False

	Field: UnsavedChanges_NoButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x1E0
		Has Default: False

	Field: UnsavedChanges_YesButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x1E8
		Has Default: False

	Field: Label1Prefab
		Type: ProjectM.UI.CustomGameSettings_Label
		Offset in Defining Type: 0x1F0
		Has Default: False

	Field: Label2Prefab
		Type: ProjectM.UI.CustomGameSettings_Label
		Offset in Defining Type: 0x1F8
		Has Default: False

	Field: Label3Prefab
		Type: ProjectM.UI.CustomGameSettings_Label
		Offset in Defining Type: 0x200
		Has Default: False

	Field: CheckboxPrefab
		Type: ProjectM.UI.CustomGameSettings_Checkbox
		Offset in Defining Type: 0x208
		Has Default: False

	Field: SliderPrefab
		Type: ProjectM.UI.CustomGameSettings_Slider
		Offset in Defining Type: 0x210
		Has Default: False

	Field: SelectorPrefab
		Type: ProjectM.UI.CustomGameSettings_Selector
		Offset in Defining Type: 0x218
		Has Default: False

	Field: FromToTimePrefab
		Type: ProjectM.UI.CustomGameSettings_FromToTime
		Offset in Defining Type: 0x220
		Has Default: False

	Field: CustomSettingsNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x228
		Has Default: False

	Field: LK_TitleSoloCoop
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x230
		Has Default: False

	Field: LK_TitleHost
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x240
		Has Default: False

	Field: LK_MaxPlayers
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x250
		Has Default: False

	Field: LK_MaxPlayers_Tooltip
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x260
		Has Default: False

	Field: LK_ClanSize
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x270
		Has Default: False

	Field: LK_ClanSize_Tooltip
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x280
		Has Default: False

	Field: LK_Custom
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x290
		Has Default: False

	Field: LK_Show
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x2A0
		Has Default: False

	Field: SettingsLocalizationMapping
		Type: GameBalanceSettingsMapping
		Offset in Defining Type: 0x2B0
		Has Default: False

	Field: LK_GameMode
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x2B8
		Has Default: False

	Field: _FromView
		Type: ProjectM.UI.ViewLocation
		Offset in Defining Type: 0x2C8
		Has Default: False

	Field: _CurrentViewState
		Type: ProjectM.UI.PlayHostMenuView/ViewState
		Offset in Defining Type: 0x2CC
		Has Default: False

	Field: _HostMode
		Type: ProjectM.UI.PlayHostMenuView/HostMode
		Offset in Defining Type: 0x2D0
		Has Default: False

	Field: _SelectedGameMode
		Type: ProjectM.GameModeSelectionFlow
		Offset in Defining Type: 0x2D4
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x2D8
		Has Default: False

	Field: _ServerSaves
		Type: System.Collections.Generic.List`1<ProjectM.SaveFileData>
		Offset in Defining Type: 0x2E0
		Has Default: False

	Field: _SaveEntries
		Type: StunShared.UI.UI_Cache`1<ProjectM.UI.SaveListEntryComponent>
		Offset in Defining Type: 0x2E8
		Has Default: False

	Field: _Selected
		Type: System.Int32
		Offset in Defining Type: 0x2F0
		Has Default: False

	Field: _ServerHostSettings
		Type: ProjectM.ServerHostSettings
		Offset in Defining Type: 0x2F8
		Has Default: False

	Field: _ServerGameSettings
		Type: ProjectM.ServerGameSettings
		Offset in Defining Type: 0x300
		Has Default: False

	Field: _ServerGameSettings_Edit
		Type: ProjectM.ServerGameSettings
		Offset in Defining Type: 0x308
		Has Default: False

	Field: _PresetEntriesCache
		Type: StunShared.UI.UI_Cache`1<ProjectM.UI.SavedServerSettingsPresetEntry>
		Offset in Defining Type: 0x310
		Has Default: False

	Field: _DayLengths
		Type: System.Single[]
		Offset in Defining Type: 0x318
		Has Default: False

	Field: _SaveNameRegex
		Type: System.Text.RegularExpressions.Regex
		Offset in Defining Type: 0x320
		Has Default: False

	Field: _PresetEntries
		Type: System.Collections.Generic.List`1<ProjectM.UI.SavedServerSettingsPresetEntry>
		Offset in Defining Type: 0x328
		Has Default: False

	Field: _SelectedPresetEntry
		Type: ProjectM.UI.SavedServerSettingsPresetEntry
		Offset in Defining Type: 0x330
		Has Default: False

	Field: _CastlePvPWeekdayFromToTime
		Type: ProjectM.UI.CustomGameSettings_FromToTime
		Offset in Defining Type: 0x338
		Has Default: False

	Field: _CastlePvPWeekendFromToTime
		Type: ProjectM.UI.CustomGameSettings_FromToTime
		Offset in Defining Type: 0x340
		Has Default: False

	Field: _PlayerPvPWeekdayFromToTime
		Type: ProjectM.UI.CustomGameSettings_FromToTime
		Offset in Defining Type: 0x348
		Has Default: False

	Field: _PlayerPvPWeekendFromToTime
		Type: ProjectM.UI.CustomGameSettings_FromToTime
		Offset in Defining Type: 0x350
		Has Default: False

	Field: _PlayerPvPDamageModeSelector
		Type: ProjectM.UI.CustomGameSettings_Selector
		Offset in Defining Type: 0x358
		Has Default: False

	Field: _CastleHeartDamageModeSelector
		Type: ProjectM.UI.CustomGameSettings_Selector
		Offset in Defining Type: 0x360
		Has Default: False

	Field: _CastleUnderAttackTimerSlider
		Type: ProjectM.UI.CustomGameSettings_Slider
		Offset in Defining Type: 0x368
		Has Default: False

	Field: _CastleSiegeTimerSlider
		Type: ProjectM.UI.CustomGameSettings_Slider
		Offset in Defining Type: 0x370
		Has Default: False

	Field: _SiegeWeaponHealthSelector
		Type: ProjectM.UI.CustomGameSettings_Selector
		Offset in Defining Type: 0x378
		Has Default: False

	Field: _FreeCastleClaimCheckbox
		Type: ProjectM.UI.CustomGameSettings_Checkbox
		Offset in Defining Type: 0x380
		Has Default: False

	Field: _FreeCastleDestroyCheckbox
		Type: ProjectM.UI.CustomGameSettings_Checkbox
		Offset in Defining Type: 0x388
		Has Default: False

	Field: _AnnounceSiegeWeaponSpawnCheckbox
		Type: ProjectM.UI.CustomGameSettings_Checkbox
		Offset in Defining Type: 0x390
		Has Default: False

	Field: _ShowSiegeWeaponMapIconCheckbox
		Type: ProjectM.UI.CustomGameSettings_Checkbox
		Offset in Defining Type: 0x398
		Has Default: False

	Field: VBloodUnitFields
		Type: System.Collections.Generic.List`1<UnityEngine.MonoBehaviour>
		Offset in Defining Type: 0x3A0
		Has Default: False

	Field: JournalFields
		Type: System.Collections.Generic.List`1<UnityEngine.MonoBehaviour>
		Offset in Defining Type: 0x3A8
		Has Default: False

	Method: get_UserPresetsPath:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x01E1E810
		Ram Offset 0x181e1fa10
		Virtual Method Slot: 65535

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E133D0
		Ram Offset 0x181e145d0
		Virtual Method Slot: 65535

	Method: OpenURL:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1C4D0
		Ram Offset 0x181e1d6d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: url
			Type: System.String
			Default Value: 
	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1CED0
		Ram Offset 0x181e1e0d0
		Virtual Method Slot: 65535

	Method: InitInitData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E14FC0
		Ram Offset 0x181e161c0
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1C2C0
		Ram Offset 0x181e1d4c0
		Virtual Method Slot: 65535

	Method: Init_HostSelectHosting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: Init_HostSavedServer:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1ADB0
		Ram Offset 0x181e1bfb0
		Virtual Method Slot: 65535

	Method: Init_HostNewServer:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1A830
		Ram Offset 0x181e1ba30
		Virtual Method Slot: 65535

	Method: SetGameMode:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1CB50
		Ram Offset 0x181e1dd50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameMode
			Type: ProjectM.GameModeType
			Default Value: 
		Parameter 1:
			Name: initializeSettings
			Type: System.Boolean
			Default Value: True
	Method: OnGameModeChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1C2F0
		Ram Offset 0x181e1d4f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: oldIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: newIndex
			Type: System.Int32
			Default Value: 
	Method: InitGameSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E14DF0
		Ram Offset 0x181e15ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameMode
			Type: ProjectM.GameModeSelectionFlow
			Default Value: 
	Method: TryGetPresetFileNameByHostMode:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01E1D8D0
		Ram Offset 0x181e1ead0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hostMode
			Type: ProjectM.UI.PlayHostMenuView/HostMode
			Default Value: 
		Parameter 1:
			Name: fileName
			Type: System.String
			Default Value: 
	Method: TryGetPresetFileNameByGameMode:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01E1D820
		Ram Offset 0x181e1ea20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameMode
			Type: ProjectM.GameModeType
			Default Value: 
		Parameter 1:
			Name: fileName
			Type: System.String
			Default Value: 
	Method: TryGetPresetIndexByGameMode:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01E1D980
		Ram Offset 0x181e1eb80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameMode
			Type: ProjectM.GameModeSelectionFlow
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: CheckGameSettingsPresetMatch:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E14290
		Ram Offset 0x181e15490
		Virtual Method Slot: 65535

	Method: TryFindMatchingPreset:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01E1D3F0
		Ram Offset 0x181e1e5f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: presetHash
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: presetType
			Type: ProjectM.UI.ServerSettingsPresetType
			Default Value: 
		Parameter 2:
			Name: template
			Type: ProjectM.ServerGameSettingsTemplate
			Default Value: 
	Method: Init_CustomSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E153F0
		Ram Offset 0x181e165f0
		Virtual Method Slot: 65535

	Method: TryGetVBloodUnitSetting:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01E1D9C0
		Ram Offset 0x181e1ebc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameSetting
			Type: ProjectM.ServerGameSettings
			Default Value: 
		Parameter 1:
			Name: vBloodId
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: setting
			Type: ProjectM.VBloodUnitSetting
			Default Value: 
	Method: AddOrSetVBloodUnitSetting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E127F0
		Ram Offset 0x181e139f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameSetting
			Type: ProjectM.ServerGameSettings
			Default Value: 
		Parameter 1:
			Name: setting
			Type: ProjectM.VBloodUnitSetting
			Default Value: 
		Parameter 2:
			Name: defaultLevel
			Type: System.Int32
			Default Value: 
	Method: UpdateShowPlayerInteractionConditionals:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1E0C0
		Ram Offset 0x181e1f2c0
		Virtual Method Slot: 65535

	Method: IndexToDayLength:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E14D20
		Ram Offset 0x181e15f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sgsGTM
			Type: ProjectM.GameTimeModifiers
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: dayTimes
			Type: ProjectM.GameTimeModifiers[]
			Default Value: 
		Parameter 3:
			Name: defaultIndex
			Type: System.Int32
			Default Value: 2
	Method: DayLengthToIndex:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x01E14B90
		Ram Offset 0x181e15d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gtm
			Type: ProjectM.GameTimeModifiers
			Default Value: 
		Parameter 1:
			Name: a
			Type: ProjectM.GameTimeModifiers[]
			Default Value: 
		Parameter 2:
			Name: defaultIndex
			Type: System.Int32
			Default Value: 2
	Method: SecondsToDayLength:
		Accessibility: Private
		Return Type: ProjectM.UI.PlayHostMenuView/DayLength
		File Offset 0x01E1CA10
		Ram Offset 0x181e1dc10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: duration
			Type: System.Single
			Default Value: 
	Method: DayLengthToSeconds:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x01E14C20
		Ram Offset 0x181e15e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dayLength
			Type: ProjectM.UI.PlayHostMenuView/DayLength
			Default Value: 
	Method: ClearCustomSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E148A0
		Ram Offset 0x181e15aa0
		Virtual Method Slot: 65535

	Method: SwitchView:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1CF60
		Ram Offset 0x181e1e160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: ProjectM.UI.PlayHostMenuView/ViewState
			Default Value: 
	Method: AddHeader1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E12670
		Ram Offset 0x181e13870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: AddHeader2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E126F0
		Ram Offset 0x181e138f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: AddHeader3:
		Accessibility: Private
		Return Type: ProjectM.UI.CustomGameSettings_Label
		File Offset 0x01E12770
		Ram Offset 0x181e13970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: AddCheckbox:
		Accessibility: Private
		Return Type: ProjectM.UI.CustomGameSettings_Checkbox
		File Offset 0x01E121F0
		Ram Offset 0x181e133f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: identifier
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: defValue
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: initValue
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: onValueChange
			Type: System.Action`1<System.Boolean>
			Default Value: 
	Method: AddFromToTime:
		Accessibility: Private
		Return Type: ProjectM.UI.CustomGameSettings_FromToTime
		File Offset 0x01E12440
		Ram Offset 0x181e13640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: identifier
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: defValue
			Type: ProjectM.StartEndTimeData
			Default Value: 
		Parameter 2:
			Name: initValue
			Type: ProjectM.StartEndTimeData
			Default Value: 
		Parameter 3:
			Name: onValueChange
			Type: System.Action`1<ProjectM.StartEndTimeData>
			Default Value: 
	Method: AddSlider:
		Accessibility: Private
		Return Type: ProjectM.UI.CustomGameSettings_Slider
		File Offset 0x01E130F0
		Ram Offset 0x181e142f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: identifier
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: sliderMinValue
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: sliderMaxValue
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: defValue
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: initValue
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: decimals
			Type: System.Int32
			Default Value: 
		Parameter 6:
			Name: wholeNumbers
			Type: System.Boolean
			Default Value: 
		Parameter 7:
			Name: onValueChange
			Type: System.Action`1<System.Single>
			Default Value: 
	Method: AddSlider:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E12DC0
		Ram Offset 0x181e13fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: identifier
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: sliderMinValue
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: sliderMaxValue
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: defValue
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: initValue
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: decimals
			Type: System.Int32
			Default Value: 
		Parameter 7:
			Name: wholeNumbers
			Type: System.Boolean
			Default Value: 
		Parameter 8:
			Name: onValueChange
			Type: System.Action`1<System.Single>
			Default Value: 
	Method: AddSelector:
		Accessibility: Private
		Return Type: ProjectM.UI.CustomGameSettings_Selector
		File Offset 0x01E12980
		Ram Offset 0x181e13b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: identifier
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: defValue
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: initValue
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: keys
			Type: System.Collections.Generic.List`1<StunLocalization.LocalizationKey>
			Default Value: 
		Parameter 4:
			Name: loopAround
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: useIndexIndicator
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: onValueChange
			Type: System.Action`2<System.Int32, System.Int32>
			Default Value: 
	Method: AddSelector:
		Accessibility: Private
		Return Type: ProjectM.UI.CustomGameSettings_Selector
		File Offset 0x01E12B30
		Ram Offset 0x181e13d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: identifier
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: defValue
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: initValue
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: keys
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
		Parameter 4:
			Name: loopAround
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: useIndexIndicator
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: onValueChange
			Type: System.Action`2<System.Int32, System.Int32>
			Default Value: 
	Method: CheckForSettingsChanges:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E14200
		Ram Offset 0x181e15400
		Virtual Method Slot: 65535

	Method: ServerNameInputField_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1CAB0
		Ram Offset 0x181e1dcb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: PasswordInputField_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1C5D0
		Ram Offset 0x181e1d7d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: ServerDescriptionInputField_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: MaxUsersInputField_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1B5C0
		Ram Offset 0x181e1c7c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: CheckStartNewButton:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E14730
		Ram Offset 0x181e15930
		Virtual Method Slot: 65535

	Method: CheckSaveNameOK:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01E14470
		Ram Offset 0x181e15670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: saveName
			Type: System.String
			Default Value: 
	Method: CheckServerNameOK:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01E146F0
		Ram Offset 0x181e158f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: OnButtonClick_Join:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E010A0
		Ram Offset 0x181e022a0
		Virtual Method Slot: 65535

	Method: OnButtonClick_HostNewServer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E1B630
		Ram Offset 0x181e1c830
		Virtual Method Slot: 65535

	Method: OnButtonClick_HostSavedServer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E1BBC0
		Ram Offset 0x181e1cdc0
		Virtual Method Slot: 65535

	Method: OnButtonClick_OpenAdvancedOptions:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1BF10
		Ram Offset 0x181e1d110
		Virtual Method Slot: 65535

	Method: OnButtonClick_CloseAdvancedOptions:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1B5E0
		Ram Offset 0x181e1c7e0
		Virtual Method Slot: 65535

	Method: OnButtonClick_StartNewServer:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1B5E0
		Ram Offset 0x181e1c7e0
		Virtual Method Slot: 65535

	Method: OnButtonClick_BackToMainMenu:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E010B0
		Ram Offset 0x181e022b0
		Virtual Method Slot: 65535

	Method: GoBack:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E010B0
		Ram Offset 0x181e022b0
		Virtual Method Slot: 65535

	Method: HostSelectBackButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E010B0
		Ram Offset 0x181e022b0
		Virtual Method Slot: 65535

	Method: HostNewBackButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E14CF0
		Ram Offset 0x181e15ef0
		Virtual Method Slot: 65535

	Method: OnButtonClick_OpenSavePresetPopup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1BF70
		Ram Offset 0x181e1d170
		Virtual Method Slot: 65535

	Method: InitSavePresetPopup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E15300
		Ram Offset 0x181e16500
		Virtual Method Slot: 65535

	Method: CheckSavePresetButton:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E14680
		Ram Offset 0x181e15880
		Virtual Method Slot: 65535

	Method: OnValueChange_PresetNameInputField:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E14680
		Ram Offset 0x181e15880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.String
			Default Value: 
	Method: OnButtonClick_OpenLoadPresetPopup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1BF20
		Ram Offset 0x181e1d120
		Virtual Method Slot: 65535

	Method: OnButtonClick_SaveSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1C1F0
		Ram Offset 0x181e1d3f0
		Virtual Method Slot: 65535

	Method: InitLoadPresetPopup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E152C0
		Ram Offset 0x181e164c0
		Virtual Method Slot: 65535

	Method: RefreshPresetList:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1C6E0
		Ram Offset 0x181e1d8e0
		Virtual Method Slot: 65535

	Method: LoadPresetsFromPath:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1AF40
		Ram Offset 0x181e1c140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: presetType
			Type: ProjectM.UI.ServerSettingsPresetType
			Default Value: 
		Parameter 2:
			Name: gameMode
			Type: System.Nullable`1<ProjectM.GameModeType>
			Default Value: 
	Method: TryLoadPresetbyFileName:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01E1DAD0
		Ram Offset 0x181e1ecd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fileName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: presetType
			Type: ProjectM.UI.ServerSettingsPresetType
			Default Value: 
	Method: OnPresetEntrySelected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1C340
		Ram Offset 0x181e1d540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.SavedServerSettingsPresetEntry
			Default Value: 
	Method: OnPresetEntryDeleteClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E14D90
		Ram Offset 0x181e15f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.SavedServerSettingsPresetEntry
			Default Value: 
	Method: InitDeletePrefabSubPopup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E14D90
		Ram Offset 0x181e15f90
		Virtual Method Slot: 65535

	Method: SetSelectedPresetEntry:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1CC80
		Ram Offset 0x181e1de80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.SavedServerSettingsPresetEntry
			Default Value: 
	Method: CheckLoadButton:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E143C0
		Ram Offset 0x181e155c0
		Virtual Method Slot: 65535

	Method: AdvancedSettingsBackButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E133C0
		Ram Offset 0x181e145c0
		Virtual Method Slot: 65535

	Method: BackFromAdvancedSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E14170
		Ram Offset 0x181e15370
		Virtual Method Slot: 65535

	Method: OpenUnsavedChangesPopup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1C5B0
		Ram Offset 0x181e1d7b0
		Virtual Method Slot: 65535

	Method: SettingsHasChanges:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01E1CE60
		Ram Offset 0x181e1e060
		Virtual Method Slot: 65535

	Method: OnButtonClick_CancelSavePreset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E1B5D0
		Ram Offset 0x181e1c7d0
		Virtual Method Slot: 65535

	Method: OnButtonClick_SavePreset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E1C060
		Ram Offset 0x181e1d260
		Virtual Method Slot: 65535

	Method: OnButtonClick_CancelLoadPreset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E1B5D0
		Ram Offset 0x181e1c7d0
		Virtual Method Slot: 65535

	Method: OnButtonClick_LoadPreset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E1BE60
		Ram Offset 0x181e1d060
		Virtual Method Slot: 65535

	Method: OnButtonClick_CancelDeletePreset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E14B70
		Ram Offset 0x181e15d70
		Virtual Method Slot: 65535

	Method: CloseDeletePresetSubPopup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E14B70
		Ram Offset 0x181e15d70
		Virtual Method Slot: 65535

	Method: OnButtonClick_DeletePreset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E1B5F0
		Ram Offset 0x181e1c7f0
		Virtual Method Slot: 65535

	Method: TryDeletePreset:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01E1D280
		Ram Offset 0x181e1e480
		Virtual Method Slot: 65535

	Method: OnButtonClick_UnsavedChanges_No:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1B5D0
		Ram Offset 0x181e1c7d0
		Virtual Method Slot: 65535

	Method: OnButtonClick_UnsavedChanges_Yes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1C290
		Ram Offset 0x181e1d490
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1E2B0
		Ram Offset 0x181e1f4b0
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
		File Offset 0x01E14C80
		Ram Offset 0x181e15e80
		Virtual Method Slot: 5

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: TryCloseActivePopup:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01E1D160
		Ram Offset 0x181e1e360
		Virtual Method Slot: 65535

	Method: PopupHandleBack_LoadPreset:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01E1C670
		Ram Offset 0x181e1d870
		Virtual Method Slot: 65535

	Method: IsValidFilename:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01E1AF20
		Ram Offset 0x181e1c120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fileName
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E1E680
		Ram Offset 0x181e1f880
		Virtual Method Slot: 65535

	Method: <Awake>b__102_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1B5E0
		Ram Offset 0x181e1c7e0
		Virtual Method Slot: 65535

	Method: <Awake>b__102_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1DD90
		Ram Offset 0x181e1ef90
		Virtual Method Slot: 65535

	Method: <Awake>b__102_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1DDD0
		Ram Offset 0x181e1efd0
		Virtual Method Slot: 65535

	Method: <Awake>b__102_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1DE10
		Ram Offset 0x181e1f010
		Virtual Method Slot: 65535

	Method: <Awake>b__102_4:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1DF00
		Ram Offset 0x181e1f100
		Virtual Method Slot: 65535

	Method: <Init_HostNewServer>b__109_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1B5C0
		Ram Offset 0x181e1c7c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Single
			Default Value: 
	Method: <Init_HostNewServer>b__109_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1DFF0
		Ram Offset 0x181e1f1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Boolean
			Default Value: 
	Method: <Init_HostNewServer>b__109_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1E060
		Ram Offset 0x181e1f260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: System.Single
			Default Value: 
	Method: <Update>b__205_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E1E090
		Ram Offset 0x181e1f290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: selected
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 