Type: ProjectM.MenuInputSystem:
	Base Class: 
		Unity.Entities.ComponentSystem

	Interfaces:
		ProjectM.IInputContext

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 14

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
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E00D00
		Ram Offset 0x181e01f00
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E00D30
		Ram Offset 0x181e01f30
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E00D80
		Ram Offset 0x181e01f80
		Virtual Method Slot: 7

	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E00840
		Ram Offset 0x181e01a40
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 13

	Method: TryGetLocalPlayer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01E00DB0
		Ram Offset 0x181e01fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: localUser
			Type: Unity.Entities.Entity
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 4
