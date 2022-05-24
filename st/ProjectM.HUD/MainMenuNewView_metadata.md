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
		File Offset 0x010688A0
		Ram Offset 0x1810694a0
		Virtual Method Slot: 65535

	Method: HandleLaunchParameters:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01068320
		Ram Offset 0x181068f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandLineData
			Type: ProjectM.Auth.SteamPlatformSystem/CommandLineData
			Default Value: 
	Method: SinglePlayerButton_OnClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01068720
		Ram Offset 0x181069320
		Virtual Method Slot: 65535

	Method: PlayButton_OnClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00824BE0
		Ram Offset 0x1808257e0
		Virtual Method Slot: 65535

	Method: OptionsButton_OnClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: ExtrasButton_OnClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01068310
		Ram Offset 0x181068f10
		Virtual Method Slot: 65535

	Method: ExitButton_OnClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00824A20
		Ram Offset 0x180825620
		Virtual Method Slot: 65535

	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x008248C0
		Ram Offset 0x1808254c0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01068A20
		Ram Offset 0x181069620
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
		File Offset 0x01068BC0
		Ram Offset 0x1810697c0
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535
