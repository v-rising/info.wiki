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
		File Offset 0x0277C540
		Ram Offset 0x18277d740
		Virtual Method Slot: 65535

	Method: JoinGuideButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277CB50
		Ram Offset 0x18277dd50
		Virtual Method Slot: 65535

	Method: JoinAdvancedButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277CA90
		Ram Offset 0x18277dc90
		Virtual Method Slot: 65535

	Method: SoloCoopButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277CBB0
		Ram Offset 0x18277ddb0
		Virtual Method Slot: 65535

	Method: HostServerButton_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277C740
		Ram Offset 0x18277d940
		Virtual Method Slot: 65535

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277CC50
		Ram Offset 0x18277de50
		Virtual Method Slot: 65535

	Method: InitInitData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277C7E0
		Ram Offset 0x18277d9e0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0277CCD0
		Ram Offset 0x18277ded0
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E02070
		Ram Offset 0x181e03270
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
	Method: GoBack:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E00F60
		Ram Offset 0x181e02160
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
