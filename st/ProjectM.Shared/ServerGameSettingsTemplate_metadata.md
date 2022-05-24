Type: ProjectM.ServerGameSettingsTemplate:
	Base Class: 
		ProjectM.Shared.SettingsBase

	Interfaces:

	Field: Name
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Description
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Settings
		Type: ProjectM.ServerGameSettings
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BC2F90
		Ram Offset 0x180bc3b90
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BC2FB0
		Ram Offset 0x180bc3bb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BC2F10
		Ram Offset 0x180bc3b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: description
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: settings
			Type: ProjectM.ServerGameSettings
			Default Value: 