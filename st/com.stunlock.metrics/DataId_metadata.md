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
		File Offset 0x00E9E2E0
		Ram Offset 0x180e9eee0
		Virtual Method Slot: 65535

	Method: op_Equality:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02590770
		Ram Offset 0x182591370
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
		File Offset 0x025903D0
		Ram Offset 0x182590fd0
		Virtual Method Slot: 0

		Parameter 0:
			Name: obj
			Type: System.Object
			Default Value: 
	Method: Equals:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0258EFD0
		Ram Offset 0x18258fbd0
		Virtual Method Slot: 4

		Parameter 0:
			Name: id
			Type: StunMetrics.DataId
			Default Value: 
	Method: GetHashCode:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x0258F030
		Ram Offset 0x18258fc30
		Virtual Method Slot: 2

	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x025904E0
		Ram Offset 0x1825910e0
		Virtual Method Slot: 3

	Method: GetDataId:
		Accessibility: Public
		Return Type: StunMetrics.DataId
		File Offset 0x02590490
		Ram Offset 0x182591090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: idCollection
			Type: StunMetrics.Collections.SafeIdCollection_RWLock
			Default Value: 