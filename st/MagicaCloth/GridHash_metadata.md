Type: MagicaCloth.GridHash:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		MagicaCloth.GridHash/Point

	Field: gridMap
		Type: System.Collections.Generic.Dictionary`2<System.UInt32,System.Collections.Generic.List`1<MagicaCloth.GridHash/Point>>
		Offset in Defining Type: 0x10
		Has Default: False

	Field: gridSize
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA7DA0
		Ram Offset 0x181fa89a0
		Virtual Method Slot: 4

		Parameter 0:
			Name: gridSize
			Type: System.Single
			Default Value: 0.1
	Method: AddPoint:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA7BC0
		Ram Offset 0x181fa87c0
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
		File Offset 0x01FA81C0
		Ram Offset 0x181fa8dc0
		Virtual Method Slot: 6

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: id
			Type: System.Int32
			Default Value: 
	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA7D50
		Ram Offset 0x181fa8950
		Virtual Method Slot: 65535

	Method: GetGridPos:
		Accessibility: Public
		Return Type: Unity.Mathematics.int3
		File Offset 0x01FA8020
		Ram Offset 0x181fa8c20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: gridSize
			Type: System.Single
			Default Value: 
	Method: GetGridHash:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x01FA7FD0
		Ram Offset 0x181fa8bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.int3
			Default Value: 
	Method: GetGridHash:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x01FA7E20
		Ram Offset 0x181fa8a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: gridSize
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA8340
		Ram Offset 0x181fa8f40
		Virtual Method Slot: 65535
