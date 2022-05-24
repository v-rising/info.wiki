Type: ProjectM.LineTraversal2D:
	Base Class: 
		System.ValueType

	Interfaces:

	Static Field: MAX_ITERATIONS
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 10000

	Field: iterations
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ty
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: tx
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: deltatx
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: deltaty
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Field: di
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False

	Field: dj
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: i
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: j
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: iend
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: jend
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _GridSizeX
		Type: System.Int32
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: _GridSizeY
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _CellSize
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Method: get_X:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D37F80
		Ram Offset 0x180d39180
		Virtual Method Slot: 65535

	Method: get_Y:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D29A80
		Ram Offset 0x180d2ac80
		Virtual Method Slot: 65535

	Method: get_XY:
		Accessibility: Public
		Return Type: Unity.Mathematics.int2
		File Offset 0x02581C10
		Ram Offset 0x182582e10
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02581B50
		Ram Offset 0x182582d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cellSize
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: gridSizeX
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: gridSizeY
			Type: System.Int32
			Default Value: 
	Method: InitializeTraversal:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025812A0
		Ram Offset 0x1825824a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x1
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: x2
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: y1
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: y2
			Type: System.Single
			Default Value: 
	Method: UpdateTraversal:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02581520
		Ram Offset 0x182582720
		Virtual Method Slot: 65535
