Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventOptionsInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ApiVersion
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_EventId
		Type: System.UInt32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: m_EventName
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_EventType
		Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonEventType
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_ParamDefsCount
		Type: System.UInt32
		Offset in Defining Type: 0x14
		Has Default: False

	Field: m_ParamDefs
		Type: System.IntPtr
		Offset in Defining Type: 0x18
		Has Default: False

	Method: set_EventId:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0129BC80
		Ram Offset 0x18129ce80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: set_EventName:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025BBCC0
		Ram Offset 0x1825bcec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: set_EventType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonEventType
			Default Value: 
	Method: set_ParamDefs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025BBD30
		Ram Offset 0x1825bcf30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventParamDef[]
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025BBC10
		Ram Offset 0x1825bce10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatCommon.RegisterEventOptions
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025BBB80
		Ram Offset 0x1825bcd80
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025BBB10
		Ram Offset 0x1825bcd10
		Virtual Method Slot: 5
