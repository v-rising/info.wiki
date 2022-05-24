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
		File Offset 0x03B12850
		Ram Offset 0x183b13a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: desiredJobCount
			Type: System.Int32
			Default Value: -1
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B126F0
		Ram Offset 0x183b138f0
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
		File Offset 0x03B11EC0
		Ram Offset 0x183b130c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: UnityEngine.Transform
			Default Value: 
	Method: Remove:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B12570
		Ram Offset 0x183b13770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: Exist:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03B12430
		Ram Offset 0x183b13630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: Exist:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03B12380
		Ram Offset 0x183b13580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: UnityEngine.Transform
			Default Value: 
	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03B129B0
		Ram Offset 0x183b13bb0
		Virtual Method Slot: 65535

	Method: get_Length:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 65535

	Method: get_Item:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x03B12A00
		Ram Offset 0x183b13c00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03B12490
		Ram Offset 0x183b13690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: UnityEngine.Transform
			Default Value: 
	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B120B0
		Ram Offset 0x183b132b0
		Virtual Method Slot: 65535

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B122C0
		Ram Offset 0x183b134c0
		Virtual Method Slot: 4

	Method: GetTransformAccessArray:
		Accessibility: Public
		Return Type: UnityEngine.Jobs.TransformAccessArray
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 65535
