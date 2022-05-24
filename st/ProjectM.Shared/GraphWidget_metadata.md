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
		File Offset 0x0189CC30
		Ram Offset 0x18189d830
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
		File Offset 0x0189C670
		Ram Offset 0x18189d270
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
		File Offset 0x0189CAF0
		Ram Offset 0x18189d6f0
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
		File Offset 0x0189C090
		Ram Offset 0x18189cc90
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