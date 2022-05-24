Type: ProjectM.StunDebug.VectorOnScreenWidget:
	Base Class: 
		ProjectM.StunDebug.DebugWidget

	Interfaces:

	Field: Vector
		Type: UnityEngine.Vector2
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Color
		Type: UnityEngine.Color
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Size
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027E5DC0
		Ram Offset 0x1827e6fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: vector
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 2:
			Name: size
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: color
			Type: UnityEngine.Color
			Default Value: 
	Method: SetData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027E5DA0
		Ram Offset 0x1827e6fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: direction
			Type: UnityEngine.Vector2
			Default Value: 
	Method: DrawOnScreen:
		Accessibility: Public
		Return Type: UnityEngine.Rect
		File Offset 0x027E5A80
		Ram Offset 0x1827e6c80
		Virtual Method Slot: 5

		Parameter 0:
			Name: rect
			Type: UnityEngine.Rect
			Default Value: 
		Parameter 1:
			Name: z
			Type: System.Single
			Default Value: 