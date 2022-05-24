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
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_LineRenderer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879290
		Ram Offset 0x180879e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.LineRenderer
			Default Value: 
	Method: Awake:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0487D9E0
		Ram Offset 0x18487e5e0
		Virtual Method Slot: 65535

	Method: CalculateThrowArc:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0487DB70
		Ram Offset 0x18487e770
		Virtual Method Slot: 65535

	Method: CalculateStandard:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0487DA30
		Ram Offset 0x18487e630
		Virtual Method Slot: 65535

	Method: Reset:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0487E190
		Ram Offset 0x18487ed90
		Virtual Method Slot: 65535

	Method: SetPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0487E1E0
		Ram Offset 0x18487ede0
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
		File Offset 0x0487DFE0
		Ram Offset 0x18487ebe0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0487E280
		Ram Offset 0x18487ee80
		Virtual Method Slot: 65535
