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
		File Offset 0x02581F70
		Ram Offset 0x182583170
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
		File Offset 0x02581F40
		Ram Offset 0x182583140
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
		File Offset 0x02581DE0
		Ram Offset 0x182582fe0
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
		File Offset 0x02581C30
		Ram Offset 0x182582e30
		Virtual Method Slot: 4

		Parameter 0:
			Name: camera
			Type: UnityEngine.Camera
			Default Value: 