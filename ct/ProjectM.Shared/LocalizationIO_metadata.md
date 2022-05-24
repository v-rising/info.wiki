Type: StunLocalization.LocalizationIO:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		StunLocalization.LocalizationIO/JsonStructure
		StunLocalization.LocalizationIO/<>c

	Static Field: LocalizationPath
		Type: System.String
		Offset in Defining Type: 0x745AB14
		Has Default: False

	Method: Export:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02583060
		Ram Offset 0x182584260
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
		File Offset 0x02582530
		Ram Offset 0x182583730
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
		File Offset 0x02585300
		Ram Offset 0x182586500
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
		File Offset 0x02584C60
		Ram Offset 0x182585e60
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
		File Offset 0x02584FC0
		Ram Offset 0x1825861c0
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
		File Offset 0x02583B80
		Ram Offset 0x182584d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stream
			Type: System.IO.Stream
			Default Value: 
	Method: ImportCSV:
		Accessibility: Public
		Return Type: System.Collections.Generic.Dictionary`2<System.Guid, System.String>
		File Offset 0x02583840
		Ram Offset 0x182584a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: stream
			Type: System.IO.Stream
			Default Value: 
	Method: ImportJson:
		Accessibility: Public
		Return Type: System.Collections.Generic.Dictionary`2<ProjectM.AssetGuid, System.String>
		File Offset 0x02583980
		Ram Offset 0x182584b80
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
		File Offset 0x025847A0
		Ram Offset 0x1825859a0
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
		File Offset 0x02584150
		Ram Offset 0x182585350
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
		File Offset 0x02583590
		Ram Offset 0x182584790
		Virtual Method Slot: 65535

	Method: RemoveGUIDSAtPath:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02583E50
		Ram Offset 0x182585050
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
		File Offset 0x025836E0
		Ram Offset 0x1825848e0
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02585960
		Ram Offset 0x182586b60
		Virtual Method Slot: 65535
