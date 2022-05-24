Type: ProjectM.GraphicsPresets:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: HighPreset
		Type: ProjectM.GraphicsSettings
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: MediumPreset
		Type: ProjectM.GraphicsSettings
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: LowPreset
		Type: ProjectM.GraphicsSettings
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: Initialized
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Method: DefinePresets:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033C3850
		Ram Offset 0x1833c4a50
		Virtual Method Slot: 65535

	Method: GetCurrentPreset:
		Accessibility: Public
		Return Type: ProjectM.PresetMode
		File Offset 0x033C3D80
		Ram Offset 0x1833c4f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: ProjectM.GraphicsSettings
			Default Value: 
	Method: CopyNonPresetSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033C3600
		Ram Offset 0x1833c4800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: ProjectM.GraphicsSettings
			Default Value: 
		Parameter 1:
			Name: preset
			Type: ProjectM.GraphicsSettings
			Default Value: 
	Method: CopyPreset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033C36B0
		Ram Offset 0x1833c48b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: ProjectM.GraphicsSettings
			Default Value: 
		Parameter 1:
			Name: mode
			Type: ProjectM.PresetMode
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535
