Type: Epic.OnlineServices.AntiCheatCommon.LogEventOptionsInternal:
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

	Field: m_EventId
		Type: System.UInt32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_ParamsCount
		Type: System.UInt32
		Offset in Defining Type: 0x14
		Has Default: False

	Field: m_Params
		Type: System.IntPtr
		Offset in Defining Type: 0x18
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
	Method: set_EventId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: set_Params:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF36B0
		Ram Offset 0x182ef48b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPair[]
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF3680
		Ram Offset 0x182ef4880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatCommon.LogEventOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF35E0
		Ram Offset 0x182ef47e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF3570
		Ram Offset 0x182ef4770
		Virtual Method Slot: 5
