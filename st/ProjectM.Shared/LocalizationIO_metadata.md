Type: StunLocalization.LocalizationIO:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		StunLocalization.LocalizationIO/JsonStructure
		StunLocalization.LocalizationIO/<>c

	Static Field: LocalizationPath
		Type: System.String
		Offset in Defining Type: 0x33CF0
		Has Default: False

	Method: Export:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DA9620
		Ram Offset 0x180daa220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localization
			Type: StunLocalization.DevLocalization
			Default Value: 
		Parameter 1:
			Name: settings
			Type: StunLocalization.ExportSettings
			Default Value: 
		Parameter 2:
			Name: exportCount
			Type: System.Int32
			Default Value: 
	Method: ExportFile:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DA8AF0
		Ram Offset 0x180da96f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: StunLocalization.ExportSettings
			Default Value: 
		Parameter 1:
			Name: nodes
			Type: System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>
			Default Value: 
		Parameter 2:
			Name: filename
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: exportCount
			Type: System.Int32
			Default Value: 
	Method: _ExportXML:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DAB8C0
		Ram Offset 0x180dac4c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: filePath
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: includeKeyInDescription
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: nodes
			Type: System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>
			Default Value: 
	Method: _ExportKV:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DAB220
		Ram Offset 0x180dabe20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fileName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: exportIdentifier
			Type: StunLocalization.ExportIdentifierType
			Default Value: 
		Parameter 2:
			Name: nodes
			Type: System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>
			Default Value: 
	Method: _ExportKV:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DAB580
		Ram Offset 0x180dac180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fileName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: nodes
			Type: System.Collections.Generic.Dictionary`2<System.Guid, System.String>
			Default Value: 
	Method: ImportKV:
		Accessibility: Public
		Return Type: System.Collections.Generic.Dictionary`2<System.Guid, System.String>
		File Offset 0x00DAA140
		Ram Offset 0x180daad40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stream
			Type: System.IO.Stream
			Default Value: 
	Method: ImportCSV:
		Accessibility: Public
		Return Type: System.Collections.Generic.Dictionary`2<System.Guid, System.String>
		File Offset 0x00DA9E00
		Ram Offset 0x180daaa00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stream
			Type: System.IO.Stream
			Default Value: 
	Method: ImportJson:
		Accessibility: Public
		Return Type: System.Collections.Generic.Dictionary`2<ProjectM.AssetGuid, System.String>
		File Offset 0x00DA9F40
		Ram Offset 0x180daab40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fileName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: codes
			Type: System.Collections.Generic.List`1<StunLocalization.LocalizationCode>
			Default Value: 
	Method: _ExportJSON:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DAAD60
		Ram Offset 0x180dab960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fileName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: nodes
			Type: System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>
			Default Value: 
	Method: _ExportCSV:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DAA710
		Ram Offset 0x180dab310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fileName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: includeKeyInDescription
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: exportIdentifier
			Type: StunLocalization.ExportIdentifierType
			Default Value: 
		Parameter 3:
			Name: nodes
			Type: System.Collections.Generic.List`1<StunLocalization.LocalizationTreeNode>
			Default Value: 
	Method: GetAvailableExportSettings:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<StunLocalization.ExportSettings>
		File Offset 0x00DA9B50
		Ram Offset 0x180daa750
		Virtual Method Slot: 65535

	Method: RemoveGUIDSAtPath:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DAA410
		Ram Offset 0x180dab010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: guidsToRemove
			Type: System.Collections.Generic.List`1<System.Guid>
			Default Value: 
	Method: GetCodes:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<StunLocalization.LocalizationCode>
		File Offset 0x00DA9CA0
		Ram Offset 0x180daa8a0
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DABF20
		Ram Offset 0x180dacb20
		Virtual Method Slot: 65535
