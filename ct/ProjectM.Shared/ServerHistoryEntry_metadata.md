Type: ProjectM.Shared.ServerHistoryEntry:
	Base Class: 
		System.Object

	Interfaces:

	Field: SessionGUID
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Name
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ConnectAddress
		Type: Stunlock.Network.ConnectAddress
		Offset in Defining Type: 0x20
		Has Default: False

	Field: HideInContinue
		Type: System.Boolean
		Offset in Defining Type: 0x50
		Has Default: False

	Field: QueryPort
		Type: System.UInt16
		Offset in Defining Type: 0x52
		Has Default: False

	Field: UTCLastPlayed
		Type: System.Int64
		Offset in Defining Type: 0x58
		Has Default: False

	Field: Version
		Type: System.Int32
		Offset in Defining Type: 0x60
		Has Default: False

	Field: UserId
		Type: System.UInt64
		Offset in Defining Type: 0x68
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
