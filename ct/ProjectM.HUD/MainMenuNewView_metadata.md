Type: ProjectM.UI.MainMenuNewView:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.IInputContext

	Static Field: InitialRefreshDone
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MenuCollection
		Type: ProjectM.UI.MenuCollection
		Offset in Defining Type: 0x18
		Has Default: False

	Field: DebugServerListButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x20
		Has Default: False

	Field: DebugStartHeartbeatButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: VideoImage
		Type: UnityEngine.UI.RawImage
		Offset in Defining Type: 0x38
		Has Default: False

	Field: VideoPlayer
		Type: UnityEngine.Video.VideoPlayer
		Offset in Defining Type: 0x40
		Has Default: False

	Field: VideoAlpha
		Type: UnityEngine.CanvasGroup
		Offset in Defining Type: 0x48
		Has Default: False

	Field: VideoFadeInTime
		Type: System.Single
		Offset in Defining Type: 0x50
		Has Default: False

	Field: News
		Type: ProjectM.UI.NewsPanel
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _SteamPlatformSystem
		Type: ProjectM.Auth.SteamPlatformSystem
		Offset in Defining Type: 0x60
		Has Default: False

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0284A970
		Ram Offset 0x18284bb70
		Virtual Method Slot: 65535

	Method: HandleLaunchParameters:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0284A310
		Ram Offset 0x18284b510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandLineData
			Type: ProjectM.Auth.SteamPlatformSystem/CommandLineData
			Default Value: 
	Method: SinglePlayerButton_OnClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0284A7F0
		Ram Offset 0x18284b9f0
		Virtual Method Slot: 65535

	Method: PlayButton_OnClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E010B0
		Ram Offset 0x181e022b0
		Virtual Method Slot: 65535

	Method: OptionsButton_OnClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: ExtrasButton_OnClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0284A300
		Ram Offset 0x18284b500
		Virtual Method Slot: 65535

	Method: ExitButton_OnClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E00EE0
		Ram Offset 0x181e020e0
		Virtual Method Slot: 65535

	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E00D80
		Ram Offset 0x181e01f80
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0284AAF0
		Ram Offset 0x18284bcf0
		Virtual Method Slot: 65535

	Method: InitialRefresh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0284A710
		Ram Offset 0x18284b910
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
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 5

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0284ABC0
		Ram Offset 0x18284bdc0
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535
