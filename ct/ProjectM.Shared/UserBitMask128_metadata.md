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
		File Offset 0x027E40B0
		Ram Offset 0x1827e52b0
		Virtual Method Slot: 65535

	Method: get_IsEmpty:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027E4070
		Ram Offset 0x1827e5270
		Virtual Method Slot: 65535

	Method: SetUserBit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027E3FE0
		Ram Offset 0x1827e51e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userIndex
			Type: System.Int32
			Default Value: 
	Method: RemoveUserBit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027E3F50
		Ram Offset 0x1827e5150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: userIndex
			Type: System.Int32
			Default Value: 
	Method: op_BitwiseAnd:
		Accessibility: Public
		Return Type: ProjectM.Network.UserBitMask128
		File Offset 0x027E40C0
		Ram Offset 0x1827e52c0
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
		File Offset 0x027E4150
		Ram Offset 0x1827e5350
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
		File Offset 0x027E41E0
		Ram Offset 0x1827e53e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Network.UserBitMask128
			Default Value: 
	Method: BitwiseAndIntoAInverted:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027E3B00
		Ram Offset 0x1827e4d00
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
		File Offset 0x027E3BD0
		Ram Offset 0x1827e4dd0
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
		File Offset 0x027E3A90
		Ram Offset 0x1827e4c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128>
			Default Value: 
	Method: GetUsers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027E3EC0
		Ram Offset 0x1827e50c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: users
			Type: Unity.Collections.NativeList`1<System.Int32>
			Default Value: 
	Method: GetUsers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027E3E30
		Ram Offset 0x1827e5030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: users
			Type: Unity.Collections.NativeList`1<System.Byte>
			Default Value: 
	Method: GetUsers:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027E3C90
		Ram Offset 0x1827e4e90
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
		File Offset 0x027E3D60
		Ram Offset 0x1827e4f60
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