Type: MagicaCloth.ReferenceDataBuilder`1:
	Base Class: 
		System.Object

	Interfaces:

	Field: indexCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: dataList
		Type: System.Collections.Generic.List`1<T>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: indexToDataIndexList
		Type: System.Collections.Generic.List`1<System.Collections.Generic.List`1<System.Int32>>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: dataIndexToIndexList
		Type: System.Collections.Generic.List`1<System.Collections.Generic.List`1<System.Int32>>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: Init:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05151A40
		Ram Offset 0x185152640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: indexCount
			Type: System.Int32
			Default Value: 
	Method: AddData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0514D4A0
		Ram Offset 0x18514e0a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: T
			Default Value: 
		Parameter 1:
			Name: indexes
			Type: System.Int32[]
			Default Value: 
	Method: GetDirectReferenceData:
		Accessibility: Public
		Return Type: System.ValueTuple`2<System.Collections.Generic.List`1<MagicaCloth.ReferenceDataIndex>, System.Collections.Generic.List`1<T>>
		File Offset 0x0514E6D0
		Ram Offset 0x18514f2d0
		Virtual Method Slot: 65535

	Method: GetIndirectReferenceData:
		Accessibility: Public
		Return Type: System.ValueTuple`3<System.Collections.Generic.List`1<MagicaCloth.ReferenceDataIndex>, System.Collections.Generic.List`1<System.Int32>, System.Collections.Generic.List`1<System.Collections.Generic.List`1<System.Int32>>>
		File Offset 0x05151100
		Ram Offset 0x185151d00
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05151D40
		Ram Offset 0x185152940
		Virtual Method Slot: 65535
