Type: ProjectM.UI.Join_PasswordView:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.IInputContext

	Field: ConnectButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CancelButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x20
		Has Default: False

	Field: PasswordInput
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _PasswordGameConnect
		Type: System.Nullable`1<ProjectM.PasswordGameConnect>
		Offset in Defining Type: 0x30
		Has Default: False

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E0D250
		Ram Offset 0x181e0e450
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
	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023FEC50
		Ram Offset 0x1823ffe50
		Virtual Method Slot: 65535

	Method: Cancel:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E00F60
		Ram Offset 0x181e02160
		Virtual Method Slot: 65535

	Method: Connect:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023FEDD0
		Ram Offset 0x1823fffd0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023FEFA0
		Ram Offset 0x1824001a0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535

	Method: <Awake>b__6_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x023FEDD0
		Ram Offset 0x1823fffd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.String
			Default Value: 