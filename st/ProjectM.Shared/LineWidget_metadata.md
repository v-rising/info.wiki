Type: ProjectM.StunDebug.LineWidget:
	Base Class: 
		ProjectM.StunDebug.DebugWidget

	Interfaces:

	Field: _Name
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Color
		Type: UnityEngine.Color
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _StartPosition
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _EndPosition
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x3C
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DA84C0
		Ram Offset 0x180da90c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: color
			Type: UnityEngine.Color
			Default Value: 
	Method: SetData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DA8490
		Ram Offset 0x180da9090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: startPos
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: endPos
			Type: UnityEngine.Vector3
			Default Value: 
	Method: DrawOnScreen:
		Accessibility: Public
		Return Type: UnityEngine.Rect
		File Offset 0x00DA8330
		Ram Offset 0x180da8f30
		Virtual Method Slot: 5

		Parameter 0:
			Name: rect
			Type: UnityEngine.Rect
			Default Value: 
		Parameter 1:
			Name: z
			Type: System.Single
			Default Value: 
	Method: DrawInWorld:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00DA8180
		Ram Offset 0x180da8d80
		Virtual Method Slot: 4

		Parameter 0:
			Name: camera
			Type: UnityEngine.Camera
			Default Value: 