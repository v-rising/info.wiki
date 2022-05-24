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
		File Offset 0x04A1D5F0
		Ram Offset 0x184a1e1f0
		Virtual Method Slot: 65535

	Method: PrimaryButtonClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A1D730
		Ram Offset 0x184a1e330
		Virtual Method Slot: 65535

	Method: SecondaryButtonClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A1DC00
		Ram Offset 0x184a1e800
		Virtual Method Slot: 65535

	Method: SetInputName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A1DD80
		Ram Offset 0x184a1e980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: SetInputName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A1DD20
		Ram Offset 0x184a1e920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: loc
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: SetInputName:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A1DEE0
		Ram Offset 0x184a1eae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputFlag
			Type: ProjectM.InputFlag
			Default Value: 
	Method: SetInputName:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04A1DDA0
		Ram Offset 0x184a1e9a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: analogInput
			Type: ProjectM.AnalogInput
			Default Value: 
	Method: SetPrimary:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A1E080
		Ram Offset 0x184a1ec80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: SetPrimary:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A1E010
		Ram Offset 0x184a1ec10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sprite
			Type: UnityEngine.Sprite
			Default Value: 
	Method: SetSecondary:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A1E160
		Ram Offset 0x184a1ed60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
	Method: SetSecondary:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A1E0F0
		Ram Offset 0x184a1ecf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sprite
			Type: UnityEngine.Sprite
			Default Value: 
	Method: ClearSecondary:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A1D6E0
		Ram Offset 0x184a1e2e0
		Virtual Method Slot: 65535

	Method: SetData:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04A1DC60
		Ram Offset 0x184a1e860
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
		File Offset 0x04A1DCC0
		Ram Offset 0x184a1e8c0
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
		File Offset 0x04A1D790
		Ram Offset 0x184a1e390
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
