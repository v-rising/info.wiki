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
		File Offset 0x01BF5450
		Ram Offset 0x181bf6050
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
		File Offset 0x01BF5820
		Ram Offset 0x181bf6420
		Virtual Method Slot: 65535

	Method: SearchNearPoint:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BF5E50
		Ram Offset 0x181bf6a50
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
		File Offset 0x01BF5AA0
		Ram Offset 0x181bf66a0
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
		File Offset 0x01BF5420
		Ram Offset 0x181bf6020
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
		File Offset 0x01BF5750
		Ram Offset 0x181bf6350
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
		File Offset 0x01BF53B0
		Ram Offset 0x181bf5fb0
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
		File Offset 0x01BF5500
		Ram Offset 0x181bf6100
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
		File Offset 0x01BF63C0
		Ram Offset 0x181bf6fc0
		Virtual Method Slot: 3

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01BF6610
		Ram Offset 0x181bf7210
		Virtual Method Slot: 65535
