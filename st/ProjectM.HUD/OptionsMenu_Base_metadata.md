Type: ProjectM.UI.OptionsMenu_Base:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.IInputContext

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00830F80
		Ram Offset 0x180831b80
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
		File Offset 0x00830F50
		Ram Offset 0x180831b50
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
		File Offset 0x00830E40
		Ram Offset 0x180831a40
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
