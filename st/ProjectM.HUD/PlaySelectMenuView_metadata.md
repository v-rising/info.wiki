Type: ProjectM.UI.PlaySelectMenuView:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.PlaySelectMenuView/InitData

	Field: SoloCoopButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x18
		Has Default: False

	Field: HostServerButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x20
		Has Default: False

	Field: JoinGuideButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x28
		Has Default: False

	Field: JoinAdvancedButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x30
		Has Default: False

	Field: BackButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _SelectedGameMode
		Type: ProjectM.GameModeSelectionFlow
		Offset in Defining Type: 0x48
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F7FBF0
		Ram Offset 0x180f807f0
		Virtual Method Slot: 65535

	Method: JoinGuideButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F801D0
		Ram Offset 0x180f80dd0
		Virtual Method Slot: 65535

	Method: JoinAdvancedButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F80140
		Ram Offset 0x180f80d40
		Virtual Method Slot: 65535

	Method: SoloCoopButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F801E0
		Ram Offset 0x180f80de0
		Virtual Method Slot: 65535

	Method: HostServerButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F7FDF0
		Ram Offset 0x180f809f0
		Virtual Method Slot: 65535

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F80280
		Ram Offset 0x180f80e80
		Virtual Method Slot: 65535

	Method: InitInitData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F7FE90
		Ram Offset 0x180f80a90
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F80300
		Ram Offset 0x180f80f00
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00825BF0
		Ram Offset 0x1808267f0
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
	Method: GoBack:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00824AA0
		Ram Offset 0x1808256a0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
