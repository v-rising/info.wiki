Type: ProjectM.InputSettings:
	Base Class: 
		ProjectM.Shared.SettingsBase

	Interfaces:

	Static Field: DefaultPath
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: LocalPath
		Type: System.String
		Offset in Defining Type: 0x8
		Has Default: False

	Field: AnalogInputMappings
		Type: System.Collections.Generic.List`1<ProjectM.AnalogInputMapping>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: KeyInputMappings
		Type: System.Collections.Generic.List`1<ProjectM.KeyInputMapping>
		Offset in Defining Type: 0x28
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018A5540
		Ram Offset 0x1818a6140
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018A5600
		Ram Offset 0x1818a6200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x018A5430
		Ram Offset 0x1818a6030
		Virtual Method Slot: 65535
