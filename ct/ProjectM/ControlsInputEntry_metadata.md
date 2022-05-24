Type: ProjectM.UI.ControlsInputEntry:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: InputName
		Type: LocalizedText
		Offset in Defining Type: 0x18
		Has Default: False

	Field: PrimaryButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x20
		Has Default: False

	Field: PrimaryKeyName
		Type: LocalizedText
		Offset in Defining Type: 0x28
		Has Default: False

	Field: PrimaryIcon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x30
		Has Default: False

	Field: SecondaryButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x38
		Has Default: False

	Field: SecondaryKeyName
		Type: LocalizedText
		Offset in Defining Type: 0x40
		Has Default: False

	Field: SecondaryIcon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _InputFlag
		Type: ProjectM.InputFlag
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _Positive
		Type: System.Boolean
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _AnalogInput
		Type: ProjectM.AnalogInput
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _OnClick
		Type: System.Action`5<ProjectM.UI.ControlsInputEntry,System.Boolean,ProjectM.InputFlag,ProjectM.AnalogInput,System.Boolean>
		Offset in Defining Type: 0x70
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0247F350
		Ram Offset 0x182480550
		Virtual Method Slot: 65535

	Method: PrimaryButtonClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0247F490
		Ram Offset 0x182480690
		Virtual Method Slot: 65535

	Method: SecondaryButtonClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0247F960
		Ram Offset 0x182480b60
		Virtual Method Slot: 65535

	Method: SetInputName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0247FAE0
		Ram Offset 0x182480ce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: SetInputName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0247FA80
		Ram Offset 0x182480c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loc
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: SetInputName:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0247FC40
		Ram Offset 0x182480e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputFlag
			Type: ProjectM.InputFlag
			Default Value: 
	Method: SetInputName:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0247FB00
		Ram Offset 0x182480d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: analogInput
			Type: ProjectM.AnalogInput
			Default Value: 
	Method: SetPrimary:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0247FDE0
		Ram Offset 0x182480fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: SetPrimary:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0247FD70
		Ram Offset 0x182480f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sprite
			Type: UnityEngine.Sprite
			Default Value: 
	Method: SetSecondary:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0247FEC0
		Ram Offset 0x1824810c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: SetSecondary:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0247FE50
		Ram Offset 0x182481050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sprite
			Type: UnityEngine.Sprite
			Default Value: 
	Method: ClearSecondary:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0247F440
		Ram Offset 0x182480640
		Virtual Method Slot: 65535

	Method: SetData:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0247F9C0
		Ram Offset 0x182480bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputSystem
			Type: ProjectM.InputSystem
			Default Value: 
		Parameter 1:
			Name: inputFlag
			Type: ProjectM.InputFlag
			Default Value: 
		Parameter 2:
			Name: onClick
			Type: System.Action`5<ProjectM.UI.ControlsInputEntry, System.Boolean, ProjectM.InputFlag, ProjectM.AnalogInput, System.Boolean>
			Default Value: 
	Method: SetData:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0247FA20
		Ram Offset 0x182480c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputSystem
			Type: ProjectM.InputSystem
			Default Value: 
		Parameter 1:
			Name: inputFlag
			Type: ProjectM.AnalogInput
			Default Value: 
		Parameter 2:
			Name: positive
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: onClick
			Type: System.Action`5<ProjectM.UI.ControlsInputEntry, System.Boolean, ProjectM.InputFlag, ProjectM.AnalogInput, System.Boolean>
			Default Value: 
	Method: Refresh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0247F4F0
		Ram Offset 0x1824806f0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
