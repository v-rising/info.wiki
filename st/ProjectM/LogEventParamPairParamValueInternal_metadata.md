Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValueInternal:
	Base Class: 
		System.ValueType

	Interfaces:
		Epic.OnlineServices.ISettable
		System.IDisposable

	Field: m_ParamValueType
		Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonEventParamType
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_ClientHandle
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_String
		Type: System.IntPtr
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_UInt32
		Type: System.UInt32
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Int32
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_UInt64
		Type: System.UInt64
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Int64
		Type: System.Int64
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Vec3f
		Type: Epic.OnlineServices.AntiCheatCommon.Vec3fInternal
		Offset in Defining Type: 0x8
		Has Default: False

	Field: m_Quat
		Type: Epic.OnlineServices.AntiCheatCommon.QuatInternal
		Offset in Defining Type: 0x8
		Has Default: False

	Method: get_ClientHandle:
		Accessibility: Public
		Return Type: System.Nullable`1<System.IntPtr>
		File Offset 0x04C1F350
		Ram Offset 0x184c1ff50
		Virtual Method Slot: 65535

	Method: set_ClientHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C1F8D0
		Ram Offset 0x184c204d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.IntPtr>
			Default Value: 
	Method: get_String:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04C1F610
		Ram Offset 0x184c20210
		Virtual Method Slot: 65535

	Method: set_String:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C1FC30
		Ram Offset 0x184c20830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_UInt32:
		Accessibility: Public
		Return Type: System.Nullable`1<System.UInt32>
		File Offset 0x04C1F6B0
		Ram Offset 0x184c202b0
		Virtual Method Slot: 65535

	Method: set_UInt32:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C1FD00
		Ram Offset 0x184c20900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.UInt32>
			Default Value: 
	Method: get_Int32:
		Accessibility: Public
		Return Type: System.Nullable`1<System.Int32>
		File Offset 0x04C1F400
		Ram Offset 0x184c20000
		Virtual Method Slot: 65535

	Method: set_Int32:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C1F9B0
		Ram Offset 0x184c205b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.Int32>
			Default Value: 
	Method: get_UInt64:
		Accessibility: Public
		Return Type: System.Nullable`1<System.UInt64>
		File Offset 0x04C1F750
		Ram Offset 0x184c20350
		Virtual Method Slot: 65535

	Method: set_UInt64:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C1FDD0
		Ram Offset 0x184c209d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.UInt64>
			Default Value: 
	Method: get_Int64:
		Accessibility: Public
		Return Type: System.Nullable`1<System.Int64>
		File Offset 0x04C1F4A0
		Ram Offset 0x184c200a0
		Virtual Method Slot: 65535

	Method: set_Int64:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C1FA80
		Ram Offset 0x184c20680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.Int64>
			Default Value: 
	Method: get_Vec3f:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
		File Offset 0x04C1F800
		Ram Offset 0x184c20400
		Virtual Method Slot: 65535

	Method: set_Vec3f:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C1FEB0
		Ram Offset 0x184c20ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
			Default Value: 
	Method: get_Quat:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.Quat
		File Offset 0x04C1F550
		Ram Offset 0x184c20150
		Virtual Method Slot: 65535

	Method: set_Quat:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C1FB60
		Ram Offset 0x184c20760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Quat
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C1EE20
		Ram Offset 0x184c1fa20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C1F2C0
		Ram Offset 0x184c1fec0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C1ED40
		Ram Offset 0x184c1f940
		Virtual Method Slot: 5
