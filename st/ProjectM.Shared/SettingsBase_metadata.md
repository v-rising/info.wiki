Type: ProjectM.Shared.SettingsBase:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.Shared.SettingsBase/JsonStringMode

	Field: <Verbose>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <ReloadOnFileChanges>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x11
		Has Default: False

	Field: _DefaultFilePath
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_Verbose:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00B5F2E0
		Ram Offset 0x180b5fee0
		Virtual Method Slot: 4

	Method: get_ReloadOnFileChanges:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00BCDAB0
		Ram Offset 0x180bce6b0
		Virtual Method Slot: 65535

	Method: set_ReloadOnFileChanges:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BCDB20
		Ram Offset 0x180bce720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_SettingsName:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x00BCDAF0
		Ram Offset 0x180bce6f0
		Virtual Method Slot: 65535

	Method: get_SettingsFullName:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x00BCDAC0
		Ram Offset 0x180bce6c0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BC2F90
		Ram Offset 0x180bc3b90
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BCD8E0
		Ram Offset 0x180bce4e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: defaultFilePath
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: loadDefault
			Type: System.Boolean
			Default Value: False
		Parameter 2:
			Name: applyEnvironmentVariables
			Type: System.Boolean
			Default Value: False
	Method: LoadDefaultFile:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BCBA80
		Ram Offset 0x180bcc680
		Virtual Method Slot: 65535

	Method: LoadFromFile:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BCC2B0
		Ram Offset 0x180bcceb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: filePath
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: logIfFileDoesntExist
			Type: System.Boolean
			Default Value: False
	Method: LoadFilesFromDirectory:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
	Method: LoadFromEnvironment:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BCC270
		Ram Offset 0x180bcce70
		Virtual Method Slot: 65535

	Method: LoadFromEnvironment:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BCBAB0
		Ram Offset 0x180bcc6b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.EnvironmentVariableTarget
			Default Value: 
	Method: TryLoadJsonFile:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BCCB10
		Ram Offset 0x180bcd710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: logWarning
			Type: System.Boolean
			Default Value: True
		Parameter 2:
			Name: defaultSettings
			Type: System.Boolean
			Default Value: False
	Method: PopulateFromJson:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BCC2E0
		Ram Offset 0x180bccee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fileContent
			Type: System.String
			Default Value: 
	Method: OverwriteDefaultSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BCC2D0
		Ram Offset 0x180bcced0
		Virtual Method Slot: 65535

	Method: SaveToPath:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BCC6F0
		Ram Offset 0x180bcd2f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: removeDefaultValues
			Type: System.Boolean
			Default Value: True
		Parameter 2:
			Name: saveWholeFile
			Type: System.Boolean
			Default Value: False
	Method: SaveToPath:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BCC350
		Ram Offset 0x180bccf50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: json
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: verbose
			Type: System.Boolean
			Default Value: False
		Parameter 3:
			Name: settingsFullName
			Type: System.String
			Default Value: 
	Method: GetJson:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x00BCB8E0
		Ram Offset 0x180bcc4e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: thing
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: defaultThing
			Type: System.Object
			Default Value: 
	Method: WriteChanges:
		Accessibility: Private
		Return Type: System.Object
		File Offset 0x00BCD090
		Ram Offset 0x180bcdc90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: writer
			Type: Newtonsoft.Json.JsonWriter
			Default Value: 
		Parameter 1:
			Name: thing
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: defaultThing
			Type: System.Object
			Default Value: 
	Method: WriteJsonFile:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BCD720
		Ram Offset 0x180bce320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
	Method: ToJsonString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00BCC960
		Ram Offset 0x180bcd560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: ProjectM.Shared.SettingsBase/JsonStringMode
			Default Value: 
		Parameter 1:
			Name: defaultValueHandling
			Type: Newtonsoft.Json.DefaultValueHandling
			Default Value: 1
	Method: FullJsonHash:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00BCB7E0
		Ram Offset 0x180bcc3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jsonString
			Type: System.String
			Default Value: 
	Method: ComputeSha256Hash:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x00BCB620
		Ram Offset 0x180bcc220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rawString
			Type: System.String
			Default Value: 
	Method: ToJsonString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00BCC7A0
		Ram Offset 0x180bcd3a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: removeDefaultValues
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: saveWholeFile
			Type: System.Boolean
			Default Value: False