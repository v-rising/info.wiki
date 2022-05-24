Type: MagicaCloth.FixedTransformAccessArray:
	Base Class: 
		System.Object

	Interfaces:
		System.IDisposable

	Field: transformArray
		Type: UnityEngine.Jobs.TransformAccessArray
		Offset in Defining Type: 0x10
		Has Default: False

	Field: nativeLength
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: emptyStack
		Type: System.Collections.Generic.Queue`1<System.Int32>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: useIndexDict
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.Int32>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: indexDict
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.Int32>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: referenceDict
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.Int32>
		Offset in Defining Type: 0x38
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA5FE0
		Ram Offset 0x181fa6be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: desiredJobCount
			Type: System.Int32
			Default Value: -1
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA5E80
		Ram Offset 0x181fa6a80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: capacity
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: desiredJobCount
			Type: System.Int32
			Default Value: 
	Method: Add:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01FA5650
		Ram Offset 0x181fa6250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: UnityEngine.Transform
			Default Value: 
	Method: Remove:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA5D00
		Ram Offset 0x181fa6900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: Exist:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01FA5BC0
		Ram Offset 0x181fa67c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: Exist:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01FA5B10
		Ram Offset 0x181fa6710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: UnityEngine.Transform
			Default Value: 
	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01FA6140
		Ram Offset 0x181fa6d40
		Virtual Method Slot: 65535

	Method: get_Length:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: get_Item:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x01FA6190
		Ram Offset 0x181fa6d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01FA5C20
		Ram Offset 0x181fa6820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: UnityEngine.Transform
			Default Value: 
	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA5840
		Ram Offset 0x181fa6440
		Virtual Method Slot: 65535

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA5A50
		Ram Offset 0x181fa6650
		Virtual Method Slot: 4

	Method: GetTransformAccessArray:
		Accessibility: Public
		Return Type: UnityEngine.Jobs.TransformAccessArray
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 65535
