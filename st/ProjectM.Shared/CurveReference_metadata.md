Type: ProjectM.CurveReference:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: CurveGuid
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: FlipY
		Type: System.Boolean
		Offset in Defining Type: 0x4
		Has Default: False

	Method: get_IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x013CB360
		Ram Offset 0x1813cbf60
		Virtual Method Slot: 65535

	Method: Evaluate:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x013CB290
		Ram Offset 0x1813cbe90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: time
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: duration
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: curveCollection
			Type: ProjectM.CurveCollection
			Default Value: 
		Parameter 3:
			Name: clamp
			Type: System.Boolean
			Default Value: False
	Method: Evaluate:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x013CB1E0
		Ram Offset 0x1813cbde0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: curveCollection
			Type: ProjectM.CurveCollection
			Default Value: 