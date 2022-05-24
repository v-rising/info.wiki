Type: ProjectM.UI.MapZoneAreaMarker:
	Base Class: 
		StunShared.UI.UIEntry

	Interfaces:

	Field: CanvasMesh
		Type: CanvasMesh
		Offset in Defining Type: 0x30
		Has Default: False

	Field: CanvasMeshRect
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _Mesh
		Type: UnityEngine.Mesh
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _NormalColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _HoverColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _V3
		Type: UnityEngine.Vector3[]
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _UV2
		Type: UnityEngine.Vector2[]
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _Indices
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _WorldCorners
		Type: UnityEngine.Vector3[]
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _Hover
		Type: System.Boolean
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _PrevHover
		Type: System.Boolean
		Offset in Defining Type: 0x89
		Has Default: False

	Field: _Time
		Type: System.Single
		Offset in Defining Type: 0x8C
		Has Default: False

	Field: _PrevFrame
		Type: System.Int32
		Offset in Defining Type: 0x90
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0107BD40
		Ram Offset 0x18107c940
		Virtual Method Slot: 65535

	Method: CheckInit:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0107BE50
		Ram Offset 0x18107ca50
		Virtual Method Slot: 65535

	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0107D7A0
		Ram Offset 0x18107e3a0
		Virtual Method Slot: 65535

	Method: SetData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0107C5E0
		Ram Offset 0x18107d1e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vertices
			Type: UnityEngine.Vector3[]
			Default Value: 
		Parameter 1:
			Name: indices
			Type: System.Int32[]
			Default Value: 
		Parameter 2:
			Name: frameIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: baseColor
			Type: UnityEngine.Color
			Default Value: 
		Parameter 4:
			Name: worldToAnchoredSpace
			Type: UnityEngine.Matrix4x4
			Default Value: 
		Parameter 5:
			Name: projSpace
			Type: UnityEngine.Matrix4x4
			Default Value: 
		Parameter 6:
			Name: mousePosition
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 7:
			Name: worldBounds
			Type: UnityEngine.Bounds
			Default Value: 
	Method: SetData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0107CB70
		Ram Offset 0x18107d770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vertices
			Type: Unity.Collections.NativeArray`1<Unity.Mathematics.float2>
			Default Value: 
		Parameter 1:
			Name: baseColor
			Type: UnityEngine.Color
			Default Value: 
		Parameter 2:
			Name: worldToAnchoredSpace
			Type: UnityEngine.Matrix4x4
			Default Value: 
		Parameter 3:
			Name: projSpace
			Type: UnityEngine.Matrix4x4
			Default Value: 
		Parameter 4:
			Name: mousePosition
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 5:
			Name: mouseInRevealedArea
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: worldBounds
			Type: UnityEngine.Bounds
			Default Value: 
	Method: IsInAnyTriangle:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0107C2E0
		Ram Offset 0x18107cee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: vertices
			Type: UnityEngine.Vector3[]
			Default Value: 
		Parameter 1:
			Name: indices
			Type: System.Int32[]
			Default Value: 
		Parameter 2:
			Name: position
			Type: UnityEngine.Vector2
			Default Value: 
	Method: BoundsFromCorners:
		Accessibility: Private
		Return Type: UnityEngine.Bounds
		File Offset 0x0107BD50
		Ram Offset 0x18107c950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: corners
			Type: UnityEngine.Vector3[]
			Default Value: 
	Method: ClearIndices:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0107BFA0
		Ram Offset 0x18107cba0
		Virtual Method Slot: 65535

	Method: Triangulate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0107D3D0
		Ram Offset 0x18107dfd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: m_points
			Type: UnityEngine.Vector3[]
			Default Value: 
	Method: Area:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x0107BC90
		Ram Offset 0x18107c890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: m_points
			Type: UnityEngine.Vector3[]
			Default Value: 
	Method: Snip:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0107D080
		Ram Offset 0x18107dc80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: m_points
			Type: UnityEngine.Vector3[]
			Default Value: 
		Parameter 1:
			Name: u
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: v
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: w
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: n
			Type: System.Int32
			Default Value: 
		Parameter 5:
			Name: V
			Type: System.Int32[]
			Default Value: 
	Method: InsideTriangle:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0107C1E0
		Ram Offset 0x18107cde0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: A
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 1:
			Name: B
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 2:
			Name: C
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 3:
			Name: P
			Type: UnityEngine.Vector2
			Default Value: 
	Method: InsideTriangle2:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0107C040
		Ram Offset 0x18107cc40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p0
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 1:
			Name: p1
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 2:
			Name: p2
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 3:
			Name: p
			Type: UnityEngine.Vector2
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0107D870
		Ram Offset 0x18107e470
		Virtual Method Slot: 65535
