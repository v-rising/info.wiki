Type: MagicaCloth.CurveParam:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: sval
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: eval
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: cval
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: useCurve
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA0FD0
		Ram Offset 0x181fa1bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA0FC0
		Ram Offset 0x181fa1bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: svalue
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: evalue
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA0FA0
		Ram Offset 0x181fa1ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bezier
			Type: MagicaCloth.BezierParam
			Default Value: 
	Method: Setup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA0EB0
		Ram Offset 0x181fa1ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bezier
			Type: MagicaCloth.BezierParam
			Default Value: 
	Method: Evaluate:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x01FA0DF0
		Ram Offset 0x181fa19f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: System.Single
			Default Value: 