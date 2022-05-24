Type: ProjectM.CursorController:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.CursorController/CursorPosition

	Static Field: _CursorType
		Type: ProjectM.CursorType
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: _CursorDatas
		Type: ProjectM.CursorData[]
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: _WasLocked
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: _LockCursorPosition
		Type: ProjectM.CursorController/CursorPosition
		Offset in Defining Type: 0x14
		Has Default: False

	Method: SetCursorPos:
		Accessibility: Private
		Return Type: System.Int64
		File Offset 0x02ADECC0
		Ram Offset 0x182adfec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: y
			Type: System.Int32
			Default Value: 
	Method: GetCursorPos:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02ADEBF0
		Ram Offset 0x182adfdf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lpPoint
			Type: ProjectM.CursorController/CursorPosition
			Default Value: 
	Method: get_CursorType:
		Accessibility: Public
		Return Type: ProjectM.CursorType
		File Offset 0x02ADF020
		Ram Offset 0x182ae0220
		Virtual Method Slot: 65535

	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02ADED50
		Ram Offset 0x182adff50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: ProjectM.CursorType
			Default Value: 
	Method: Register:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02ADEC70
		Ram Offset 0x182adfe70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cursorDatas
			Type: ProjectM.CursorData[]
			Default Value: 