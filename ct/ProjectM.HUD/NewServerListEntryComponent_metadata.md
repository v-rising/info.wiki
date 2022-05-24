Type: NewServerListEntryComponent:
	Base Class: 
		StunShared.UI.UIEntry

	Interfaces:

	Nested Types:
		NewServerListEntryComponent/<>c__DisplayClass32_0

	Field: Button
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x30
		Has Default: False

	Field: NameText
		Type: LocalizedText
		Offset in Defining Type: 0x38
		Has Default: False

	Field: GameModeText
		Type: LocalizedText
		Offset in Defining Type: 0x40
		Has Default: False

	Field: HardCoreIcon
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x48
		Has Default: False

	Field: PlayersConnectedText
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x50
		Has Default: False

	Field: ClanSizeText
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x58
		Has Default: False

	Field: ActivityText
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x60
		Has Default: False

	Field: Data
		Type: ProjectM.UI.ServerListEntryUIData
		Offset in Defining Type: 0x68
		Has Default: False

	Field: RecommendedIcon
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x100
		Has Default: False

	Field: HasPasswordIcon
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x108
		Has Default: False

	Field: DedicatedServerIcon
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x110
		Has Default: False

	Field: ApprovedSettingsIcon
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x118
		Has Default: False

	Field: HasCharacterIcon
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x120
		Has Default: False

	Field: FriendsPlayingIcon
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x128
		Has Default: False

	Field: DeleteEntryIcon
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x130
		Has Default: False

	Field: RecommendedKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x138
		Has Default: False

	Field: HasPasswordKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x148
		Has Default: False

	Field: DedicatedServerKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x158
		Has Default: False

	Field: ApprovedSettingsKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x168
		Has Default: False

	Field: HasCharacterKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x178
		Has Default: False

	Field: FriendsPlayingKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x188
		Has Default: False

	Field: HardCoreKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x198
		Has Default: False

	Field: OnlineNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: OfflineText
		Type: LocalizedText
		Offset in Defining Type: 0x1B0
		Has Default: False

	Field: ServerOfflineKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1B8
		Has Default: False

	Field: ServerWrongVersionKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1C8
		Has Default: False

	Field: OfflineNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x1D8
		Has Default: False

	Field: ServerFullColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x1E0
		Has Default: False

	Field: ServerNotFullColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x1F0
		Has Default: False

	Field: Color_GameMode_PvE
		Type: UnityEngine.Color
		Offset in Defining Type: 0x200
		Has Default: False

	Field: Color_GameMode_PvP
		Type: UnityEngine.Color
		Offset in Defining Type: 0x210
		Has Default: False

	Field: Color_GameMode_MPvP
		Type: UnityEngine.Color
		Offset in Defining Type: 0x220
		Has Default: False

	Method: Initialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E090C0
		Ram Offset 0x181e0a2c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: onClick
			Type: System.Action`1<NewServerListEntryComponent>
			Default Value: 
		Parameter 1:
			Name: onDoubleClick
			Type: System.Action`1<NewServerListEntryComponent>
			Default Value: 
		Parameter 2:
			Name: onDeleteClicked
			Type: System.Action`1<NewServerListEntryComponent>
			Default Value: 
	Method: RefreshData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E094E0
		Ram Offset 0x181e0a6e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: uiData
			Type: ProjectM.UI.ServerListEntryUIData
			Default Value: 
		Parameter 1:
			Name: isSelected
			Type: System.Boolean
			Default Value: 
	Method: GetGameModeColor:
		Accessibility: Private
		Return Type: UnityEngine.Color
		File Offset 0x01E09080
		Ram Offset 0x181e0a280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameMode
			Type: ProjectM.GameModeType
			Default Value: 
		Parameter 1:
			Name: isHardCore
			Type: System.Boolean
			Default Value: 
	Method: ShowIcon:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E09D20
		Ram Offset 0x181e0af20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: button
			Type: ProjectM.UI.SimpleStunButton
			Default Value: 
		Parameter 1:
			Name: key
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: ShowIcon:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E09C80
		Ram Offset 0x181e0ae80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: button
			Type: ProjectM.UI.SimpleStunButton
			Default Value: 
		Parameter 1:
			Name: text
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535
