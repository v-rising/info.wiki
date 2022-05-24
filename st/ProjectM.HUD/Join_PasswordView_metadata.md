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
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 5

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CC9C70
		Ram Offset 0x180cca870
		Virtual Method Slot: 65535

	Method: Cancel:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00824AA0
		Ram Offset 0x1808256a0
		Virtual Method Slot: 65535

	Method: Connect:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CC9DF0
		Ram Offset 0x180cca9f0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CC9FC0
		Ram Offset 0x180ccabc0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535

	Method: <Awake>b__6_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CC9DF0
		Ram Offset 0x180cca9f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.String
			Default Value: 