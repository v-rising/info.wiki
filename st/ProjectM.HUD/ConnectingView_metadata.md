Type: ProjectM.UI.ConnectingView:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.IInputContext

	Field: CanvasGroup
		Type: UnityEngine.CanvasGroup
		Offset in Defining Type: 0x18
		Has Default: False

	Field: LoadingText
		Type: TMPro.TextMeshProUGUI
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ReadyText
		Type: TMPro.TextMeshProUGUI
		Offset in Defining Type: 0x28
		Has Default: False

	Field: BackgroundButton
		Type: UnityEngine.UI.Button
		Offset in Defining Type: 0x30
		Has Default: False

	Field: BackButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x38
		Has Default: False

	Field: LoadingMessage
		Type: LocalizedText
		Offset in Defining Type: 0x40
		Has Default: False

	Field: LK_Initializing
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x48
		Has Default: False

	Field: LK_StartingUp
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x58
		Has Default: False

	Field: LK_Connecting
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x68
		Has Default: False

	Field: LK_Loading
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x78
		Has Default: False

	Field: LK_Ready
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x88
		Has Default: False

	Field: LK_Error
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x98
		Has Default: False

	Field: LK_ServerStarting
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: LK_VersionMismatch
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: LocalizedStatusMessages
		Type: ProjectM.UI.LocalizedStatusMessagesAsset
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: CharacterCreationScenePrefab
		Type: ProjectM.CustomizationBrowser
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: _ConnectStartedTime
		Type: System.Single
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: _FramesSinceConnectStarted
		Type: System.Int32
		Offset in Defining Type: 0xE4
		Has Default: False

	Field: _ForceShowBackButton
		Type: System.Boolean
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: _Ready
		Type: System.Boolean
		Offset in Defining Type: 0xE9
		Has Default: False

	Field: _CustomizationBrowser
		Type: ProjectM.CustomizationBrowser
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: _FadeOut
		Type: System.Boolean
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: _EditorSettings
		Type: ProjectM.EditorSettings
		Offset in Defining Type: 0x100
		Has Default: False

	Field: _GotoCharacterScreenDone
		Type: System.Boolean
		Offset in Defining Type: 0x108
		Has Default: False

	Field: _GameBootstrap
		Type: ProjectM.GameBootstrap
		Offset in Defining Type: 0x110
		Has Default: False

	Field: _GameConnect
		Type: System.Nullable`1<ProjectM.GameConnect>
		Offset in Defining Type: 0x118
		Has Default: False

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01101160
		Ram Offset 0x181101d60
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01101140
		Ram Offset 0x181101d40
		Virtual Method Slot: 65535

	Method: BackButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00824AA0
		Ram Offset 0x1808256a0
		Virtual Method Slot: 65535

	Method: BackgroundButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01101120
		Ram Offset 0x181101d20
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01101440
		Ram Offset 0x181102040
		Virtual Method Slot: 65535

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00830E20
		Ram Offset 0x180831a20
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
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 5

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
