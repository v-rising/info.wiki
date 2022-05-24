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
		File Offset 0x00C76A80
		Ram Offset 0x180c77c80
		Virtual Method Slot: 4

	Method: get_ReloadOnFileChanges:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DCB1E0
		Ram Offset 0x180dcc3e0
		Virtual Method Slot: 65535

	Method: set_ReloadOnFileChanges:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCB240
		Ram Offset 0x180dcc440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_SettingsName:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x010304D0
		Ram Offset 0x1810316d0
		Virtual Method Slot: 65535

	Method: get_SettingsFullName:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x010F7300
		Ram Offset 0x1810f8500
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022A67D0
		Ram Offset 0x1822a79d0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022B1150
		Ram Offset 0x1822b2350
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
		File Offset 0x022AF2F0
		Ram Offset 0x1822b04f0
		Virtual Method Slot: 65535

	Method: LoadFromFile:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022AFB20
		Ram Offset 0x1822b0d20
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
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
	Method: LoadFromEnvironment:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022AFAE0
		Ram Offset 0x1822b0ce0
		Virtual Method Slot: 65535

	Method: LoadFromEnvironment:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022AF320
		Ram Offset 0x1822b0520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: System.EnvironmentVariableTarget
			Default Value: 
	Method: TryLoadJsonFile:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022B0380
		Ram Offset 0x1822b1580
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
		File Offset 0x022AFB50
		Ram Offset 0x1822b0d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fileContent
			Type: System.String
			Default Value: 
	Method: OverwriteDefaultSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022AFB40
		Ram Offset 0x1822b0d40
		Virtual Method Slot: 65535

	Method: SaveToPath:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022AFF60
		Ram Offset 0x1822b1160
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
		File Offset 0x022AFBC0
		Ram Offset 0x1822b0dc0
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
		File Offset 0x022AF150
		Ram Offset 0x1822b0350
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
		File Offset 0x022B0900
		Ram Offset 0x1822b1b00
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
		File Offset 0x022B0F90
		Ram Offset 0x1822b2190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
	Method: ToJsonString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x022B01D0
		Ram Offset 0x1822b13d0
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
		File Offset 0x022AF050
		Ram Offset 0x1822b0250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: jsonString
			Type: System.String
			Default Value: 
	Method: ComputeSha256Hash:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x022AEE90
		Ram Offset 0x1822b0090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rawString
			Type: System.String
			Default Value: 
	Method: ToJsonString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x022B0010
		Ram Offset 0x1822b1210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: removeDefaultValues
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: saveWholeFile
			Type: System.Boolean
			Default Value: False