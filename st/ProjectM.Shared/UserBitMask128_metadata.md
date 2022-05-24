Type: ProjectM.Network.UserBitMask128:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Value
		Type: Unity.Mathematics.int4
		Offset in Defining Type: 0x0
		Has Default: False

	Method: get_None:
		Accessibility: Public
		Return Type: ProjectM.Network.UserBitMask128
		File Offset 0x00FE7990
		Ram Offset 0x180fe8590
		Virtual Method Slot: 65535

	Method: get_IsEmpty:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FE7950
		Ram Offset 0x180fe8550
		Virtual Method Slot: 65535

	Method: SetUserBit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FE78C0
		Ram Offset 0x180fe84c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userIndex
			Type: System.Int32
			Default Value: 
	Method: RemoveUserBit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FE7830
		Ram Offset 0x180fe8430
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userIndex
			Type: System.Int32
			Default Value: 
	Method: op_BitwiseAnd:
		Accessibility: Public
		Return Type: ProjectM.Network.UserBitMask128
		File Offset 0x00FE79A0
		Ram Offset 0x180fe85a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: left
			Type: ProjectM.Network.UserBitMask128
			Default Value: 
		Parameter 1:
			Name: right
			Type: ProjectM.Network.UserBitMask128
			Default Value: 
	Method: op_BitwiseOr:
		Accessibility: Public
		Return Type: ProjectM.Network.UserBitMask128
		File Offset 0x00FE7A30
		Ram Offset 0x180fe8630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: left
			Type: ProjectM.Network.UserBitMask128
			Default Value: 
		Parameter 1:
			Name: right
			Type: ProjectM.Network.UserBitMask128
			Default Value: 
	Method: op_OnesComplement:
		Accessibility: Public
		Return Type: ProjectM.Network.UserBitMask128
		File Offset 0x00FE7AC0
		Ram Offset 0x180fe86c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Network.UserBitMask128
			Default Value: 
	Method: BitwiseAndIntoAInverted:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FE73E0
		Ram Offset 0x180fe7fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128>
			Default Value: 
		Parameter 1:
			Name: b
			Type: Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128>
			Default Value: 
	Method: BitwiseAndIntoA:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FE74B0
		Ram Offset 0x180fe80b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128>
			Default Value: 
		Parameter 1:
			Name: b
			Type: Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128>
			Default Value: 
	Method: AnySet:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FE7370
		Ram Offset 0x180fe7f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128>
			Default Value: 
	Method: GetUsers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FE77A0
		Ram Offset 0x180fe83a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: users
			Type: Unity.Collections.NativeList`1<System.Int32>
			Default Value: 
	Method: GetUsers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FE7710
		Ram Offset 0x180fe8310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: users
			Type: Unity.Collections.NativeList`1<System.Byte>
			Default Value: 
	Method: GetUsers:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FE7570
		Ram Offset 0x180fe8170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bitset
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: userOffset
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: users
			Type: Unity.Collections.NativeList`1<System.Int32>
			Default Value: 
	Method: GetUsers:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FE7640
		Ram Offset 0x180fe8240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bitset
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: userOffset
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: users
			Type: Unity.Collections.NativeList`1<System.Byte>
			Default Value: 