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
		File Offset 0x0189CF70
		Ram Offset 0x18189db70
		Virtual Method Slot: 65535

	Method: GetCurrentPreset:
		Accessibility: Public
		Return Type: ProjectM.PresetMode
		File Offset 0x0189D4A0
		Ram Offset 0x18189e0a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: ProjectM.GraphicsSettings
			Default Value: 
	Method: CopyNonPresetSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0189CD20
		Ram Offset 0x18189d920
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
		File Offset 0x0189CDD0
		Ram Offset 0x18189d9d0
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
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535
