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
		File Offset 0x00C71E00
		Ram Offset 0x180c73000
		Virtual Method Slot: 65535

	Method: set_ParamValueType:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00DCC620
		Ram Offset 0x180dcd820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.AntiCheatCommonEventParamType
			Default Value: 
	Method: get_ClientHandle:
		Accessibility: Public
		Return Type: System.Nullable`1<System.IntPtr>
		File Offset 0x02EF52A0
		Ram Offset 0x182ef64a0
		Virtual Method Slot: 65535

	Method: set_ClientHandle:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF5DF0
		Ram Offset 0x182ef6ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.IntPtr>
			Default Value: 
	Method: get_String:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02EF5560
		Ram Offset 0x182ef6760
		Virtual Method Slot: 65535

	Method: set_String:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF6070
		Ram Offset 0x182ef7270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_UInt32:
		Accessibility: Public
		Return Type: System.Nullable`1<System.UInt32>
		File Offset 0x02EF5600
		Ram Offset 0x182ef6800
		Virtual Method Slot: 65535

	Method: set_UInt32:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF6110
		Ram Offset 0x182ef7310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.UInt32>
			Default Value: 
	Method: get_Int32:
		Accessibility: Public
		Return Type: System.Nullable`1<System.Int32>
		File Offset 0x02EF5360
		Ram Offset 0x182ef6560
		Virtual Method Slot: 65535

	Method: set_Int32:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF5E90
		Ram Offset 0x182ef7090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.Int32>
			Default Value: 
	Method: get_UInt64:
		Accessibility: Public
		Return Type: System.Nullable`1<System.UInt64>
		File Offset 0x02EF56A0
		Ram Offset 0x182ef68a0
		Virtual Method Slot: 65535

	Method: set_UInt64:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF61B0
		Ram Offset 0x182ef73b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.UInt64>
			Default Value: 
	Method: get_Int64:
		Accessibility: Public
		Return Type: System.Nullable`1<System.Int64>
		File Offset 0x02EF5400
		Ram Offset 0x182ef6600
		Virtual Method Slot: 65535

	Method: set_Int64:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF5F30
		Ram Offset 0x182ef7130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Nullable`1<System.Int64>
			Default Value: 
	Method: get_Vec3f:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
		File Offset 0x02EF5760
		Ram Offset 0x182ef6960
		Virtual Method Slot: 65535

	Method: set_Vec3f:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF6250
		Ram Offset 0x182ef7450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
			Default Value: 
	Method: get_Quat:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.Quat
		File Offset 0x02EF54C0
		Ram Offset 0x182ef66c0
		Virtual Method Slot: 65535

	Method: set_Quat:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF5FD0
		Ram Offset 0x182ef71d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Quat
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue
		File Offset 0x02EF5B10
		Ram Offset 0x182ef6d10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.IntPtr
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue
		File Offset 0x02EF5910
		Ram Offset 0x182ef6b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue
		File Offset 0x02EF5D50
		Ram Offset 0x182ef6f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt32
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue
		File Offset 0x02EF5870
		Ram Offset 0x182ef6a70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue
		File Offset 0x02EF5C30
		Ram Offset 0x182ef6e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.UInt64
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue
		File Offset 0x02EF59F0
		Ram Offset 0x182ef6bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue
		File Offset 0x02EF5800
		Ram Offset 0x182ef6a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Vec3f
			Default Value: 
	Method: op_Implicit:
		Accessibility: Public
		Return Type: Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValue
		File Offset 0x02EF5980
		Ram Offset 0x182ef6b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Epic.OnlineServices.AntiCheatCommon.Quat
			Default Value: 
	Method: Set:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02EF4CA0
		Ram Offset 0x182ef5ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: other
			Type: System.Nullable`1<Epic.OnlineServices.AntiCheatCommon.LogEventParamPairParamValueInternal>
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EF4BD0
		Ram Offset 0x182ef5dd0
		Virtual Method Slot: 4

		Parameter 0:
			Name: other
			Type: System.Object
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
