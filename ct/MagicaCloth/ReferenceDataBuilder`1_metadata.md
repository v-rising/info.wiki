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
		File Offset 0x0575F5C0
		Ram Offset 0x1857607c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: indexCount
			Type: System.Int32
			Default Value: 
	Method: AddData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0575B020
		Ram Offset 0x18575c220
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
		File Offset 0x0575C250
		Ram Offset 0x18575d450
		Virtual Method Slot: 65535

	Method: GetIndirectReferenceData:
		Accessibility: Public
		Return Type: System.ValueTuple`3<System.Collections.Generic.List`1<MagicaCloth.ReferenceDataIndex>, System.Collections.Generic.List`1<System.Int32>, System.Collections.Generic.List`1<System.Collections.Generic.List`1<System.Int32>>>
		File Offset 0x0575EC80
		Ram Offset 0x18575fe80
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0575F8C0
		Ram Offset 0x185760ac0
		Virtual Method Slot: 65535
