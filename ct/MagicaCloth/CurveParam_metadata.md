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
		File Offset 0x03B0D840
		Ram Offset 0x183b0ea40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x012A0460
		Ram Offset 0x1812a1660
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
		File Offset 0x03B0D820
		Ram Offset 0x183b0ea20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bezier
			Type: MagicaCloth.BezierParam
			Default Value: 
	Method: Setup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B0D730
		Ram Offset 0x183b0e930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bezier
			Type: MagicaCloth.BezierParam
			Default Value: 
	Method: Evaluate:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03B0D670
		Ram Offset 0x183b0e870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: System.Single
			Default Value: 