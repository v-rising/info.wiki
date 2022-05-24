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
		File Offset 0x02ACC920
		Ram Offset 0x182acdb20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: Unity.Collections.NativeArray`1<System.Single>
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02ACD020
		Ram Offset 0x182ace220
		Virtual Method Slot: 3

	Method: GetCsvHeader:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02ACCA40
		Ram Offset 0x182acdc40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
	Method: GetCsvRow:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02ACCDC0
		Ram Offset 0x182acdfc0
		Virtual Method Slot: 65535
