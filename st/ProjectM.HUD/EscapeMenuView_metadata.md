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
		File Offset 0x012613B0
		Ram Offset 0x181261fb0
		Virtual Method Slot: 65535

	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01261300
		Ram Offset 0x181261f00
		Virtual Method Slot: 65535

	Method: UpdateConnectionString:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01261300
		Ram Offset 0x181261f00
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012612D0
		Ram Offset 0x181261ed0
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01261430
		Ram Offset 0x181262030
		Virtual Method Slot: 65535

	Method: OnButtonClick_ResumeGame:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x012612C0
		Ram Offset 0x181261ec0
		Virtual Method Slot: 65535

	Method: OnButtonClick_Options:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00824BA0
		Ram Offset 0x1808257a0
		Virtual Method Slot: 65535

	Method: OnButtonClick_LeaveGame:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00824AA0
		Ram Offset 0x1808256a0
		Virtual Method Slot: 65535

	Method: OnButtonClick_ExitToDesktop:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00824A20
		Ram Offset 0x180825620
		Virtual Method Slot: 65535

	Method: OnButtonClick_GoToUnstuckView:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x012612B0
		Ram Offset 0x181261eb0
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
		File Offset 0x01261280
		Ram Offset 0x181261e80
		Virtual Method Slot: 5

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: ResumeGame:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012612C0
		Ram Offset 0x181261ec0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
