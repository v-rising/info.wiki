Type: ProjectM.UI.MultiplayerMenuView:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.IInputContext

	Field: MenuCollection
		Type: ProjectM.UI.MenuCollection
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ConnectIPInputField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ServerSaveName
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E08CB0
		Ram Offset 0x181e09eb0
		Virtual Method Slot: 65535

	Method: HostButton_OnClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E08A60
		Ram Offset 0x181e09c60
		Virtual Method Slot: 65535

	Method: ConnectButton_OnClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E088C0
		Ram Offset 0x181e09ac0
		Virtual Method Slot: 65535

	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: BackButton_OnClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E00F60
		Ram Offset 0x181e02160
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E08C80
		Ram Offset 0x181e09e80
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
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
		File Offset 0x01E08A30
		Ram Offset 0x181e09c30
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
