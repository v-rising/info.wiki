Type: ProjectM.UI.EscapeMenuView:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.IInputContext

	Field: MenuCollection
		Type: ProjectM.UI.MenuCollection
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ConnectionInfoRect
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ConnectionInfoText1
		Type: LocalizedText
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ConnectionInfoText2
		Type: LocalizedText
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ConnectionInfoText3
		Type: LocalizedText
		Offset in Defining Type: 0x38
		Has Default: False

	Field: CastlePvPEnabledText
		Type: LocalizedText
		Offset in Defining Type: 0x40
		Has Default: False

	Field: PlayerPvPEnabledText
		Type: LocalizedText
		Offset in Defining Type: 0x48
		Has Default: False

	Field: ConnectionInfoKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x50
		Has Default: False

	Field: StreamerModeKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _ActiveConnectionData
		Type: ProjectM.ClientBootstrapSystem/ConnectionData
		Offset in Defining Type: 0x78
		Has Default: False

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02B81860
		Ram Offset 0x182b82a60
		Virtual Method Slot: 65535

	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02B817B0
		Ram Offset 0x182b829b0
		Virtual Method Slot: 65535

	Method: UpdateConnectionString:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02B817B0
		Ram Offset 0x182b829b0
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02B81780
		Ram Offset 0x182b82980
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02B818E0
		Ram Offset 0x182b82ae0
		Virtual Method Slot: 65535

	Method: OnButtonClick_ResumeGame:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B81770
		Ram Offset 0x182b82970
		Virtual Method Slot: 65535

	Method: OnButtonClick_Options:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E01060
		Ram Offset 0x181e02260
		Virtual Method Slot: 65535

	Method: OnButtonClick_LeaveGame:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E00F60
		Ram Offset 0x181e02160
		Virtual Method Slot: 65535

	Method: OnButtonClick_ExitToDesktop:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E00EE0
		Ram Offset 0x181e020e0
		Virtual Method Slot: 65535

	Method: OnButtonClick_GoToUnstuckView:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B81760
		Ram Offset 0x182b82960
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
		File Offset 0x02B81730
		Ram Offset 0x182b82930
		Virtual Method Slot: 5

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: ResumeGame:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02B81770
		Ram Offset 0x182b82970
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
