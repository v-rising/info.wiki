Type: ProjectM.HailMessageStruct_Client:
	Base Class: 
		System.ValueType

	Interfaces:

	Static Field: VERSION
		Type: System.Byte
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0

	Field: PlatformId
		Type: System.UInt64
		Offset in Defining Type: 0x0
		Has Default: False

	Field: SessionTicket
		Type: System.Byte[]
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Password
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Version
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Method: FromConnectData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048720C0
		Ram Offset 0x184872cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: connectData
			Type: Stunlock.Network.ClientConnectData
			Default Value: 
		Parameter 1:
			Name: hailData
			Type: ProjectM.HailMessageStruct_Client
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04872110
		Ram Offset 0x184872d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBufferOut
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: hailData
			Type: ProjectM.HailMessageStruct_Client
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04871EC0
		Ram Offset 0x184872ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBufferIn
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: hailData
			Type: ProjectM.HailMessageStruct_Client
			Default Value: 