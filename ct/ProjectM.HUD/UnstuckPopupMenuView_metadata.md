Type: ProjectM.UI.UnstuckPopupMenuView:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.IInputContext

	Field: MenuCollection
		Type: ProjectM.UI.MenuCollection
		Offset in Defining Type: 0x18
		Has Default: False

	Field: BloodBoundUnstuckWarning
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x20
		Has Default: False

	Field: UnstuckWarning
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x30
		Has Default: False

	Field: WarningText
		Type: LocalizedText
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x48
		Has Default: False

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027CED40
		Ram Offset 0x1827cff40
		Virtual Method Slot: 65535

	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027CED10
		Ram Offset 0x1827cff10
		Virtual Method Slot: 65535

	Method: OnButtonClick_Decline:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027CEC40
		Ram Offset 0x1827cfe40
		Virtual Method Slot: 65535

	Method: OnButtonClick_Confirm:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027CEC80
		Ram Offset 0x1827cfe80
		Virtual Method Slot: 65535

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
		File Offset 0x027CEC50
		Ram Offset 0x1827cfe50
		Virtual Method Slot: 5

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: GoBack:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027CEC40
		Ram Offset 0x1827cfe40
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
