Type: ProjectM.PerformanceSummary_IntAggregates:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Min
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Max
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Average
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Median
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Method: Calculate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02ACD280
		Ram Offset 0x182ace480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: Unity.Collections.NativeArray`1<System.Int32>
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02ACD920
		Ram Offset 0x182aceb20
		Virtual Method Slot: 3

	Method: GetCsvHeader:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02ACD350
		Ram Offset 0x182ace550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: GetCsvRow:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02ACD6D0
		Ram Offset 0x182ace8d0
		Virtual Method Slot: 65535
