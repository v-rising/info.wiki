Type: ProjectM.Shared.ExampleSettings:
	Base Class: 
		ProjectM.Shared.SettingsBase

	Interfaces:

	Field: ServerName
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ServerRegion
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: BindAddress
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ListenPort
		Type: System.Int32
		Offset in Defining Type: 0x38
		Has Default: False

	Field: MaxUsers
		Type: System.Int32
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: MaxConnections
		Type: System.Int32
		Offset in Defining Type: 0x40
		Has Default: False

	Field: SaveGameName
		Type: System.String
		Offset in Defining Type: 0x48
		Has Default: False

	Field: SaveGamePath
		Type: System.String
		Offset in Defining Type: 0x50
		Has Default: False

	Field: SaveCount
		Type: System.Int32
		Offset in Defining Type: 0x58
		Has Default: False

	Field: AdminOnlyDebugEvents
		Type: System.Boolean
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: DisableDebugEvents
		Type: System.Boolean
		Offset in Defining Type: 0x5D
		Has Default: False

	Field: ConnectionList
		Type: System.Collections.Generic.List`1<ProjectM.Shared.ConnectionData>
		Offset in Defining Type: 0x60
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B6C4F0
		Ram Offset 0x183b6d6f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B6C640
		Ram Offset 0x183b6d840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: path
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: loadDefault
			Type: System.Boolean
			Default Value: False