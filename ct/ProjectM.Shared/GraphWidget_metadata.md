Type: ProjectM.StunDebug.GraphWidget:
	Base Class: 
		ProjectM.StunDebug.DebugWidget

	Interfaces:

	Nested Types:
		ProjectM.StunDebug.GraphWidget/DrawGraphType
		ProjectM.StunDebug.GraphWidget/DrawGraphData

	Field: _GraphData
		Type: ProjectM.StunDebug.GraphWidget/DrawGraphData
		Offset in Defining Type: 0x18
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033C3510
		Ram Offset 0x1833c4710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: drawType
			Type: ProjectM.StunDebug.GraphWidget/DrawGraphType
			Default Value: 
		Parameter 2:
			Name: curvePtr
			Type: ProjectM.StunDebug.LinearFloatCurve
			Default Value: 
		Parameter 3:
			Name: color
			Type: UnityEngine.Color
			Default Value: 
		Parameter 4:
			Name: timeLenght
			Type: System.Single
			Default Value: 
	Method: DrawOnScreen:
		Accessibility: Public
		Return Type: UnityEngine.Rect
		File Offset 0x033C2F50
		Ram Offset 0x1833c4150
		Virtual Method Slot: 5

		Parameter 0:
			Name: rect
			Type: UnityEngine.Rect
			Default Value: 
		Parameter 1:
			Name: z
			Type: System.Single
			Default Value: 
	Method: GetMinAndMaxValue:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033C33D0
		Ram Offset 0x1833c45d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: min
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: max
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: startTime
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: endTime
			Type: System.Single
			Default Value: 
	Method: DrawGraph:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033C2970
		Ram Offset 0x1833c3b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rect
			Type: UnityEngine.Rect
			Default Value: 
		Parameter 1:
			Name: z
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: startTime
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: endTime
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: drawBorder
			Type: System.Boolean
			Default Value: 