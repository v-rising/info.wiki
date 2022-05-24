Type: ProjectM.UI.SetCursorSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Field: _InputState
		Type: ProjectM.InputState
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _HudMenuSystem
		Type: ProjectM.UI.OpenHUDMenuSystem
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _ViewLocationSystem
		Type: ProjectM.UI.ViewLocationSystem
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _DisableUISettingsAccessor
		Type: SingletonAccessor`1<ProjectM.UI.DisableUISettingsSingleton>
		Offset in Defining Type: 0xC0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C3F060
		Ram Offset 0x180c3fc60
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C3F160
		Ram Offset 0x180c3fd60
		Virtual Method Slot: 9

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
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
	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C3F000
		Ram Offset 0x180c3fc00
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C3F1A0
		Ram Offset 0x180c3fda0
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C3F1F0
		Ram Offset 0x180c3fdf0
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C3F220
		Ram Offset 0x180c3fe20
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
