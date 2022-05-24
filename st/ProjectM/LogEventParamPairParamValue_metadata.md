Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue:
	Base Class: 
		System.Object

	Interfaces:
		Epic.OnlineServices.ISettable

	Field: m_ParamValueType
		Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonEventParamType
		Offset in Defining Type: 0x10
		Has Default: False

	Field: m_ClientHandle
		Type: System.Nullable`1<System.IntPtr>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: m_String
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: m_UInt32
		Type: System.Nullable`1<System.UInt32>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: m_Int32
		Type: System.Nullable`1<System.Int32>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: m_UInt64
		Type: System.Nullable`1<System.UInt64>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: m_Int64
		Type: System.Nullable`1<System.Int64>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: m_Vec3f
		Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
		Offset in Defining Type: 0x60
		Has Default: False

	Field: m_Quat
		Type: Epic.OnlineServices.AntiCheatCommon.Quat
		Offset in Defining Type: 0x68
		Has Default: False

	Method: get_ParamValueType:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonEventParamType
		File Offset 0x004C2320
		Ram Offset 0x1804c2f20
		Virtual Method Slot: 65535

	Method: set_ParamValueType:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D927F0
		Ram Offset 0x180d933f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonEventParamType
			Default Value: 
	Method: get_ClientHandle:
		Accessibility: Public
		Return Type: System.Nullable`1<System.IntPtr>
		File Offset 0x04C20650
		Ram Offset 0x184c21250
		Virtual Method Slot: 65535

	Method: set_ClientHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C211A0
		Ram Offset 0x184c21da0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.IntPtr>
			Default Value: 
	Method: get_String:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04C20910
		Ram Offset 0x184c21510
		Virtual Method Slot: 65535

	Method: set_String:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C21420
		Ram Offset 0x184c22020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_UInt32:
		Accessibility: Public
		Return Type: System.Nullable`1<System.UInt32>
		File Offset 0x04C209B0
		Ram Offset 0x184c215b0
		Virtual Method Slot: 65535

	Method: set_UInt32:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C214C0
		Ram Offset 0x184c220c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.UInt32>
			Default Value: 
	Method: get_Int32:
		Accessibility: Public
		Return Type: System.Nullable`1<System.Int32>
		File Offset 0x04C20710
		Ram Offset 0x184c21310
		Virtual Method Slot: 65535

	Method: set_Int32:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C21240
		Ram Offset 0x184c21e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.Int32>
			Default Value: 
	Method: get_UInt64:
		Accessibility: Public
		Return Type: System.Nullable`1<System.UInt64>
		File Offset 0x04C20A50
		Ram Offset 0x184c21650
		Virtual Method Slot: 65535

	Method: set_UInt64:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C21560
		Ram Offset 0x184c22160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.UInt64>
			Default Value: 
	Method: get_Int64:
		Accessibility: Public
		Return Type: System.Nullable`1<System.Int64>
		File Offset 0x04C207B0
		Ram Offset 0x184c213b0
		Virtual Method Slot: 65535

	Method: set_Int64:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C212E0
		Ram Offset 0x184c21ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.Int64>
			Default Value: 
	Method: get_Vec3f:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
		File Offset 0x04C20B10
		Ram Offset 0x184c21710
		Virtual Method Slot: 65535

	Method: set_Vec3f:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C21600
		Ram Offset 0x184c22200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
			Default Value: 
	Method: get_Quat:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.Quat
		File Offset 0x04C20870
		Ram Offset 0x184c21470
		Virtual Method Slot: 65535

	Method: set_Quat:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C21380
		Ram Offset 0x184c21f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Quat
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue
		File Offset 0x04C20EC0
		Ram Offset 0x184c21ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue
		File Offset 0x04C20CC0
		Ram Offset 0x184c218c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue
		File Offset 0x04C21100
		Ram Offset 0x184c21d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue
		File Offset 0x04C20C20
		Ram Offset 0x184c21820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue
		File Offset 0x04C20FE0
		Ram Offset 0x184c21be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue
		File Offset 0x04C20DA0
		Ram Offset 0x184c219a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue
		File Offset 0x04C20BB0
		Ram Offset 0x184c217b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue
		File Offset 0x04C20D30
		Ram Offset 0x184c21930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Quat
			Default Value: 
	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x04C20050
		Ram Offset 0x184c20c50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValueInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C1FF80
		Ram Offset 0x184c20b80
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
