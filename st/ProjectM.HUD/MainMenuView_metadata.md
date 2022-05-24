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
		File Offset 0x01068BD0
		Ram Offset 0x1810697d0
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00830F50
		Ram Offset 0x180831b50
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01069160
		Ram Offset 0x181069d60
		Virtual Method Slot: 65535

	Method: HostButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01068E60
		Ram Offset 0x181069a60
		Virtual Method Slot: 65535

	Method: ConnectButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01068DB0
		Ram Offset 0x1810699b0
		Virtual Method Slot: 65535

	Method: LaunchGame:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01069080
		Ram Offset 0x181069c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: launchData
			Type: ProjectM.GameConnect
			Default Value: 
	Method: ExitButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00824A20
		Ram Offset 0x180825620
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
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
