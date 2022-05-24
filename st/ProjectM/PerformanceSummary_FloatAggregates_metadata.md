Type: ProjectM.PerformanceSummary_FloatAggregates:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Min
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Max
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Average
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Median
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Method: Calculate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B6D0E0
		Ram Offset 0x184b6dce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: Unity.Collections.NativeArray`1<System.Single>
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04B6D7E0
		Ram Offset 0x184b6e3e0
		Virtual Method Slot: 3

	Method: GetCsvHeader:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04B6D200
		Ram Offset 0x184b6de00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: GetCsvRow:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04B6D580
		Ram Offset 0x184b6e180
		Virtual Method Slot: 65535
