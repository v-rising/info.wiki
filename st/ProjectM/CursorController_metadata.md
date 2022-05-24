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
		File Offset 0x04B7F480
		Ram Offset 0x184b80080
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
		File Offset 0x04B7F3B0
		Ram Offset 0x184b7ffb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lpPoint
			Type: ProjectM.CursorController/CursorPosition
			Default Value: 
	Method: get_CursorType:
		Accessibility: Public
		Return Type: ProjectM.CursorType
		File Offset 0x04B7F7E0
		Ram Offset 0x184b803e0
		Virtual Method Slot: 65535

	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B7F510
		Ram Offset 0x184b80110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: ProjectM.CursorType
			Default Value: 
	Method: Register:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B7F430
		Ram Offset 0x184b80030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cursorDatas
			Type: ProjectM.CursorData[]
			Default Value: 