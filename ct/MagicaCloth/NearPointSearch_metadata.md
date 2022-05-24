Type: MagicaCloth.NearPointSearch:
	Base Class: 
		MagicaCloth.GridHash

	Interfaces:

	Field: radius
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: nearDict
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.Int32>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: distDict
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.Single>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: lockPairSet
		Type: System.Collections.Generic.HashSet`1<System.UInt32>
		Offset in Defining Type: 0x38
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C30F0
		Ram Offset 0x1836c42f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: positionList
			Type: Unity.Mathematics.float3[]
			Default Value: 
		Parameter 1:
			Name: radius
			Type: System.Single
			Default Value: 
	Method: SearchNearPointAll:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C34C0
		Ram Offset 0x1836c46c0
		Virtual Method Slot: 65535

	Method: SearchNearPoint:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C3AF0
		Ram Offset 0x1836c4cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: pos
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: SearchNearPoint:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C3740
		Ram Offset 0x1836c4940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: r
			Type: System.Single
			Default Value: 
	Method: AddPoint:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C30C0
		Ram Offset 0x1836c42c0
		Virtual Method Slot: 5

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: id
			Type: System.Int32
			Default Value: 
	Method: Remove:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C33F0
		Ram Offset 0x1836c45f0
		Virtual Method Slot: 6

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: id
			Type: System.Int32
			Default Value: 
	Method: AddLockPair:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C3050
		Ram Offset 0x1836c4250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id1
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: id2
			Type: System.Int32
			Default Value: 
	Method: GetNearPointPair:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036C31A0
		Ram Offset 0x1836c43a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id1
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: id2
			Type: System.Int32
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x036C4060
		Ram Offset 0x1836c5260
		Virtual Method Slot: 3

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036C42B0
		Ram Offset 0x1836c54b0
		Virtual Method Slot: 65535
