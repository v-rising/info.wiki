Type: HybridLineRendererComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: _LineRenderer
		Type: UnityEngine.LineRenderer
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Positions
		Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ThrowCurve
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ThrowCurveNodes
		Type: System.Int32
		Offset in Defining Type: 0x2C
		Has Default: False

	Method: get_LineRenderer:
		Accessibility: Public
		Return Type: UnityEngine.LineRenderer
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: set_LineRenderer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C751B0
		Ram Offset 0x180c763b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.LineRenderer
			Default Value: 
	Method: Awake:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA90E0
		Ram Offset 0x181faa2e0
		Virtual Method Slot: 65535

	Method: CalculateThrowArc:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FA9270
		Ram Offset 0x181faa470
		Virtual Method Slot: 65535

	Method: CalculateStandard:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FA9130
		Ram Offset 0x181faa330
		Virtual Method Slot: 65535

	Method: Reset:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FA9890
		Ram Offset 0x181faaa90
		Virtual Method Slot: 65535

	Method: SetPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA98E0
		Ram Offset 0x181faaae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: positionIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: float3Value
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: Refresh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA96E0
		Ram Offset 0x181faa8e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA9980
		Ram Offset 0x181faab80
		Virtual Method Slot: 65535
