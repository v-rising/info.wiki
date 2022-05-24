Type: StunMetrics.Reporting.HistogramSnapshot:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: LastValue
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Count
		Type: System.Int64
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Max
		Type: System.Double
		Offset in Defining Type: 0x10
		Has Default: False

	Field: Min
		Type: System.Double
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Mean
		Type: System.Double
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Median
		Type: System.Nullable`1<System.Double>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Percentile75
		Type: System.Nullable`1<System.Double>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Percentile95
		Type: System.Nullable`1<System.Double>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: Percentile98
		Type: System.Nullable`1<System.Double>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: Percentile99
		Type: System.Nullable`1<System.Double>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: Percentile999
		Type: System.Nullable`1<System.Double>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: SampleSize
		Type: System.UInt32
		Offset in Defining Type: 0x88
		Has Default: False

	Field: StdDev
		Type: System.Double
		Offset in Defining Type: 0x90
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03F3CF60
		Ram Offset 0x183f3e160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lastValue
			Type: System.Double
			Default Value: 
		Parameter 1:
			Name: count
			Type: System.Int64
			Default Value: 
		Parameter 2:
			Name: max
			Type: System.Double
			Default Value: 
		Parameter 3:
			Name: min
			Type: System.Double
			Default Value: 
		Parameter 4:
			Name: mean
			Type: System.Double
			Default Value: 
		Parameter 5:
			Name: median
			Type: System.Nullable`1<System.Double>
			Default Value: 
		Parameter 6:
			Name: percentile75
			Type: System.Nullable`1<System.Double>
			Default Value: 
		Parameter 7:
			Name: percentile95
			Type: System.Nullable`1<System.Double>
			Default Value: 
		Parameter 8:
			Name: percentile98
			Type: System.Nullable`1<System.Double>
			Default Value: 
		Parameter 9:
			Name: percentile99
			Type: System.Nullable`1<System.Double>
			Default Value: 
		Parameter 10:
			Name: percentile999
			Type: System.Nullable`1<System.Double>
			Default Value: 
		Parameter 11:
			Name: sampleSize
			Type: System.UInt32
			Default Value: 
		Parameter 12:
			Name: stdDev
			Type: System.Double
			Default Value: 
	Method: Scale:
		Accessibility: Public
		Return Type: StunMetrics.Reporting.HistogramSnapshot
		File Offset 0x03F3CB00
		Ram Offset 0x183f3dd00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: factor
			Type: System.Double
			Default Value: 