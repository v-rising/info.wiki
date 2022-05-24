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
		File Offset 0x00DBD5A0
		Ram Offset 0x180dbe1a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: set_ClientType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientType
			Default Value: 
	Method: set_ClientPlatform:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DE1AF0
		Ram Offset 0x180de26f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonClientPlatform
			Default Value: 
	Method: set_AccountId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FFF30
		Ram Offset 0x184a00b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_IpAddress:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FFFA0
		Ram Offset 0x184a00ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FFE40
		Ram Offset 0x184a00a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatClient.RegisterPeerOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FFDB0
		Ram Offset 0x184a009b0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049FFD30
		Ram Offset 0x184a00930
		Virtual Method Slot: 5
