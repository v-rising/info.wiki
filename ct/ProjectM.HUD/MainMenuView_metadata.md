Type: ProjectM.UI.MainMenuView:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.IInputContext

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ConnectIPInputField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ServerSaveName
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x28
		Has Default: False

	Field: HostButton
		Type: UnityEngine.UI.Button
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ConnectButton
		Type: UnityEngine.UI.Button
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ExitButton
		Type: UnityEngine.UI.Button
		Offset in Defining Type: 0x40
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0284ABD0
		Ram Offset 0x18284bdd0
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E0D380
		Ram Offset 0x181e0e580
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0284B160
		Ram Offset 0x18284c360
		Virtual Method Slot: 65535

	Method: HostButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0284AE60
		Ram Offset 0x18284c060
		Virtual Method Slot: 65535

	Method: ConnectButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0284ADB0
		Ram Offset 0x18284bfb0
		Virtual Method Slot: 65535

	Method: LaunchGame:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0284B080
		Ram Offset 0x18284c280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: launchData
			Type: ProjectM.GameConnect
			Default Value: 
	Method: ExitButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E00EE0
		Ram Offset 0x181e020e0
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
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
