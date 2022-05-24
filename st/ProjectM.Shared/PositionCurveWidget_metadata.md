Type: ProjectM.StunDebug.PositionCurveWidget:
	Base Class: 
		ProjectM.StunDebug.DebugWidget

	Interfaces:

	Field: _Color
		Type: UnityEngine.Color
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _DrawType
		Type: ProjectM.StunDebug.PositionDrawType
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Curve
		Type: ProjectM.StunDebug.LinearVector3Curve
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011FBC60
		Ram Offset 0x1811fc860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: curvePtr
			Type: ProjectM.StunDebug.LinearVector3Curve
			Default Value: 
		Parameter 2:
			Name: drawType
			Type: ProjectM.StunDebug.PositionDrawType
			Default Value: 
		Parameter 3:
			Name: color
			Type: UnityEngine.Color
			Default Value: 
	Method: DrawInWorld:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011FB830
		Ram Offset 0x1811fc430
		Virtual Method Slot: 4

		Parameter 0:
			Name: camera
			Type: UnityEngine.Camera
			Default Value: 