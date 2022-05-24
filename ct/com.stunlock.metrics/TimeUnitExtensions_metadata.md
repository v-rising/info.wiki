Type: StunMetrics.Utils.TimeUnitExtensions:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: conversionFactors
		Type: System.Int64[,]
		Offset in Defining Type: 0x74D89E4
		Has Default: False

	Method: BuildConversionFactorsMatrix:
		Accessibility: Private
		Return Type: System.Int64[][]
		File Offset 0x03F49C70
		Ram Offset 0x183f4ae70
		Virtual Method Slot: 65535

	Method: ScalingFactorFor:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x03F49F00
		Ram Offset 0x183f4b100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sourceUnit
			Type: StunMetrics.TimeUnit
			Default Value: 
		Parameter 1:
			Name: targetUnit
			Type: StunMetrics.TimeUnit
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x03F49E30
		Ram Offset 0x183f4b030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sourceUnit
			Type: StunMetrics.TimeUnit
			Default Value: 
		Parameter 1:
			Name: targetUnit
			Type: StunMetrics.TimeUnit
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: ToNanoseconds:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x03F4A080
		Ram Offset 0x183f4b280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unit
			Type: StunMetrics.TimeUnit
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: ToSeconds:
		Accessibility: Public
		Return Type: System.Int64
		File Offset 0x03F4A0F0
		Ram Offset 0x183f4b2f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unit
			Type: StunMetrics.TimeUnit
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Int64
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03F4A160
		Ram Offset 0x183f4b360
		Virtual Method Slot: 65535
