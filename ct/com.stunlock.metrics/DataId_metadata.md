Type: StunMetrics.DataId:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IEquatable`1<StunMetrics.DataId>

	Field: ValidAtGeneration
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Index
		Type: System.UInt32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Generation
		Type: System.Byte
		Offset in Defining Type: 0x8
		Has Default: False

	Method: get_Empty:
		Accessibility: Public
		Return Type: StunMetrics.DataId
		File Offset 0x027D5990
		Ram Offset 0x1827d6b90
		Virtual Method Slot: 65535

	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03F39E70
		Ram Offset 0x183f3b070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: b
			Type: StunMetrics.DataId
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03F39AD0
		Ram Offset 0x183f3acd0
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03F386D0
		Ram Offset 0x183f398d0
		Virtual Method Slot: 4

		Parameter 0:
			Name: id
			Type: StunMetrics.DataId
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03F38730
		Ram Offset 0x183f39930
		Virtual Method Slot: 2

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03F39BE0
		Ram Offset 0x183f3ade0
		Virtual Method Slot: 3

	Method: GetDataId:
		Accessibility: Public
		Return Type: StunMetrics.DataId
		File Offset 0x03F39B90
		Ram Offset 0x183f3ad90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: idCollection
			Type: StunMetrics.Collections.SafeIdCollection_RWLock
			Default Value: 