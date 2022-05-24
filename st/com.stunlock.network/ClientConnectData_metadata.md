Type: Stunlock.Network.ClientConnectData:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: ConnectAddress
		Type: Stunlock.Network.ConnectAddress
		Offset in Defining Type: 0x0
		Has Default: False

	Field: PlatformId
		Type: System.UInt64
		Offset in Defining Type: 0x30
		Has Default: False

	Field: SessionTicket
		Type: System.Byte[]
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Password
		Type: System.String
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Version
		Type: System.Int32
		Offset in Defining Type: 0x48
		Has Default: False
