Type: Epic.OnlineServices.AntiCheatServer.RegisterClientOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_ClientHandle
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

	Method: set_ClientHandle:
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
		File Offset 0x025BBA30
		Ram Offset 0x1825bcc30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_IpAddress:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025BBAA0
		Ram Offset 0x1825bcca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025BB940
		Ram Offset 0x1825bcb40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatServer.RegisterClientOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025BB8B0
		Ram Offset 0x1825bcab0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025BB830
		Ram Offset 0x1825bca30
		Virtual Method Slot: 5
