Type: ProjectM.SaveFileData:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: SessionIdFileName
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: SessionId.json

	Field: Path
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Name
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: SessionId
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Time
		Type: System.DateTime
		Offset in Defining Type: 0x28
		Has Default: False

	Field: HostSettings
		Type: ProjectM.ServerHostSettings
		Offset in Defining Type: 0x30
		Has Default: False

	Field: GameSettings
		Type: ProjectM.ServerGameSettings
		Offset in Defining Type: 0x38
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
