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
		File Offset 0x0082C830
		Ram Offset 0x18082d430
		Virtual Method Slot: 65535

	Method: HostButton_OnClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0082C5E0
		Ram Offset 0x18082d1e0
		Virtual Method Slot: 65535

	Method: ConnectButton_OnClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0082C440
		Ram Offset 0x18082d040
		Virtual Method Slot: 65535

	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: BackButton_OnClick:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00824AA0
		Ram Offset 0x1808256a0
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0082C800
		Ram Offset 0x18082d400
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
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
		File Offset 0x0082C5B0
		Ram Offset 0x18082d1b0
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
