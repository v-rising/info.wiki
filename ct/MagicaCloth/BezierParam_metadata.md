Type: MagicaCloth.BezierParam:
	Base Class: 
		System.Object

	Interfaces:
		MagicaCloth.IDataHash

	Field: startValue
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Field: endValue
		Type: System.Single
		Offset in Defining Type: 0x14
		Has Default: False

	Field: useEndValue
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: curveValue
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: useCurveValue
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5D120
		Ram Offset 0x183c5e320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: val
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5D070
		Ram Offset 0x183c5e270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sval
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: eval
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5D0C0
		Ram Offset 0x183c5e2c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sval
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: eval
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: useEval
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: cval
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: useCval
			Type: System.Boolean
			Default Value: 
	Method: SetParam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5D040
		Ram Offset 0x183c5e240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sval
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: eval
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: useEval
			Type: System.Boolean
			Default Value: True
		Parameter 3:
			Name: cval
			Type: System.Single
			Default Value: 0
		Parameter 4:
			Name: useCval
			Type: System.Boolean
			Default Value: False
	Method: get_StartValue:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x012A1E60
		Ram Offset 0x1812a3060
		Virtual Method Slot: 65535

	Method: get_EndValue:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C5D180
		Ram Offset 0x183c5e380
		Virtual Method Slot: 65535

	Method: get_CurveValue:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C5D160
		Ram Offset 0x183c5e360
		Virtual Method Slot: 65535

	Method: get_UseCurve:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03C5D1A0
		Ram Offset 0x183c5e3a0
		Virtual Method Slot: 65535

	Method: Evaluate:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03C5CE40
		Ram Offset 0x183c5e040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Single
			Default Value: 
	Method: AutoSetup:
		Accessibility: Public
		Return Type: MagicaCloth.BezierParam
		File Offset 0x03C5CDB0
		Ram Offset 0x183c5dfb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: startVal
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: endVal
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: curveVal
			Type: System.Single
			Default Value: 0
	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C5CF30
		Ram Offset 0x183c5e130
		Virtual Method Slot: 4
