Type: Epic.OnlineServices.AntiCheatClient.RegisterPeerOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_PeerHandle
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_ClientType
		Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientType
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_ClientPlatform
		Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientPlatform
		Offset in Defining Type: 0x14
		Has Default: False

	Field: m_AccountId
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_IpAddress
		Type: System.IntPtr
		Offset in Defining Type: 0x20
		Has Default: False

	Method: set_PeerHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DCA7D0
		Ram Offset 0x181dcb9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: set_ClientType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientType
			Default Value: 
	Method: set_ClientPlatform:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC630
		Ram Offset 0x180dcd830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientPlatform
			Default Value: 
	Method: set_AccountId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025BC490
		Ram Offset 0x1825bd690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_IpAddress:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025BC500
		Ram Offset 0x1825bd700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025BC3A0
		Ram Offset 0x1825bd5a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatClient.RegisterPeerOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025BC310
		Ram Offset 0x1825bd510
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025BC290
		Ram Offset 0x1825bd490
		Virtual Method Slot: 5
