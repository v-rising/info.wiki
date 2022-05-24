Type: StunMetrics.Utils.TimeUnitExtensions:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: conversionFactors
		Type: System.Int64[,]
		Offset in Defining Type: 0x7519CFC
		Has Default: False

	Method: BuildConversionFactorsMatrix:
		Accessibility: Private
		Return Type: System.Int64[][]
		File Offset 0x025A09D0
		Ram Offset 0x1825a15d0
		Virtual Method Slot: 65535

	Method: ScalingFactorFor:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x025A0C60
		Ram Offset 0x1825a1860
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
		File Offset 0x025A0B90
		Ram Offset 0x1825a1790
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
		File Offset 0x025A0DE0
		Ram Offset 0x1825a19e0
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
		File Offset 0x025A0E50
		Ram Offset 0x1825a1a50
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
		File Offset 0x025A0EC0
		Ram Offset 0x1825a1ac0
		Virtual Method Slot: 65535
