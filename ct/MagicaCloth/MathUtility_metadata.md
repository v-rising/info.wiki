Type: MagicaCloth.MathUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: Clamp1:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03D3E3F0
		Ram Offset 0x183d3f5f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: System.Single
			Default Value: 
	Method: Clamp01:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0197BE90
		Ram Offset 0x18197d090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: System.Single
			Default Value: 
	Method: Project:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x03D44430
		Ram Offset 0x183d45630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: n
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: Angle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03D3E1A0
		Ram Offset 0x183d3f3a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v1
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: v2
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ClampVector:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x03BE9A10
		Ram Offset 0x183beac10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: minlength
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: maxlength
			Type: System.Single
			Default Value: 
	Method: ClampVector:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x03D3EBB0
		Ram Offset 0x183d3fdb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: maxlength
			Type: System.Single
			Default Value: 
	Method: ClampDistance:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x03D3EA40
		Ram Offset 0x183d3fc40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: from
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: to
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: maxlength
			Type: System.Single
			Default Value: 
	Method: ClampAngle:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03D3E440
		Ram Offset 0x183d3f640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dir
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: basedir
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: maxAngle
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: outdir
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: FromToRotation:
		Accessibility: Public
		Return Type: Unity.Mathematics.quaternion
		File Offset 0x03D3FBD0
		Ram Offset 0x183d40dd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: from
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: to
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: t
			Type: System.Single
			Default Value: 1
	Method: FromToRotation:
		Accessibility: Public
		Return Type: Unity.Mathematics.quaternion
		File Offset 0x03D40010
		Ram Offset 0x183d41210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: from
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 1:
			Name: to
			Type: Unity.Mathematics.quaternion
			Default Value: 
	Method: Angle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03BE9900
		Ram Offset 0x183beab00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 1:
			Name: b
			Type: Unity.Mathematics.quaternion
			Default Value: 
	Method: ClampAngle:
		Accessibility: Public
		Return Type: Unity.Mathematics.quaternion
		File Offset 0x03D3E8C0
		Ram Offset 0x183d3fac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: from
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 1:
			Name: to
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 2:
			Name: maxAngle
			Type: System.Single
			Default Value: 
	Method: ClosestPtPointSegmentRatio:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03D3ECD0
		Ram Offset 0x183d3fed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: c
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: a
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: b
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ClosestPtPointSegment:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x036BBDF0
		Ram Offset 0x1836bcff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: c
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: a
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: b
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: IntersectPointPlane:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03BE9D70
		Ram Offset 0x183beaf70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: planePos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: planeDir
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: pos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: outpos
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: IntersectPointPlaneDist:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03BE9B70
		Ram Offset 0x183bead70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: planePos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: planeDir
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: pos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: outPos
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: IntersectSegmentPlane:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03D42540
		Ram Offset 0x183d43740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: b
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: p
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: pn
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: opos
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: IntersectPointSphere:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03D41BB0
		Ram Offset 0x183d42db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sc
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: sr
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: pos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: outPos
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: IntersectPointSphere:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03D41D50
		Ram Offset 0x183d42f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: sc
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: sr
			Type: System.Single
			Default Value: 
	Method: IntersectRaySphere:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03D42320
		Ram Offset 0x183d43520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: d
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: sc
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: sr
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: q
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 5:
			Name: t
			Type: System.Single
			Default Value: 
	Method: IntersectLineSphare:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03D414F0
		Ram Offset 0x183d426f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: b
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: sc
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: sr
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: q
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: IntersectRayCone:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03D41DB0
		Ram Offset 0x183d42fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: o
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: d
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: c
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: v
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: cost
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: t
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: p
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: IntersectLineConeSurface:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03D40850
		Ram Offset 0x183d41a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: b
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: d
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: dlen
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: c
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 5:
			Name: v
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 6:
			Name: cost
			Type: System.Single
			Default Value: 
		Parameter 7:
			Name: c1
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 8:
			Name: c2
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 9:
			Name: p
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: IntersectLineCylinderSurface:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03D409F0
		Ram Offset 0x183d41bf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sa
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: sb
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: p
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: q
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: r
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: t
			Type: System.Single
			Default Value: 
	Method: IntersectLineCylinderSurface:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03D40D90
		Ram Offset 0x183d41f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: b
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: c1
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: c2
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: r1
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: r2
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: p
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: IntersectLineCapsule:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03D40380
		Ram Offset 0x183d41580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: b
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: c1
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: c2
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: r1
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: r2
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: p
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: IntersectTrianglePointDistance:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03D43AA0
		Ram Offset 0x183d44ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: p0
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: p1
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: p2
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: restDist
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: compressionStiffness
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: stretchStiffness
			Type: System.Single
			Default Value: 
		Parameter 7:
			Name: corr
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 8:
			Name: corr0
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 9:
			Name: corr1
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 10:
			Name: corr2
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: IntersectTrianglePointDistanceSide:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03D43080
		Ram Offset 0x183d44280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: p0
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: p1
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: p2
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: restDist
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: compressionStiffness
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: stretchStiffness
			Type: System.Single
			Default Value: 
		Parameter 7:
			Name: side
			Type: System.Single
			Default Value: 
		Parameter 8:
			Name: corr
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 9:
			Name: corr0
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 10:
			Name: corr1
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 11:
			Name: corr2
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: IntersectTrianglePointDistanceSide2:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03D426F0
		Ram Offset 0x183d438f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: p0
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: p1
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: p2
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: radius
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: restDist
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: compressionStiffness
			Type: System.Single
			Default Value: 
		Parameter 7:
			Name: stretchStiffness
			Type: System.Single
			Default Value: 
		Parameter 8:
			Name: side
			Type: System.Single
			Default Value: 
		Parameter 9:
			Name: corr
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 10:
			Name: corr0
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 11:
			Name: corr1
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 12:
			Name: corr2
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: DistanceTrianglePoint:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03D3F5C0
		Ram Offset 0x183d407c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: p0
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: p1
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: p2
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: DistanceTriangleCenter:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03D3F4B0
		Ram Offset 0x183d406b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: p0
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: p1
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: p2
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: DirectionPointTriangle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03D3F350
		Ram Offset 0x183d40550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: a
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: b
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: c
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: IntersectLineTriangle:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03D417B0
		Ram Offset 0x183d429b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: q
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: a
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: b
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: c
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 5:
			Name: hitpos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 6:
			Name: t
			Type: System.Single
			Default Value: 
		Parameter 7:
			Name: n
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: ClosestPtSegmentSegment:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03D3EDC0
		Ram Offset 0x183d3ffc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p1
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: q1
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: p2
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: q2
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: s
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: t
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: c1
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 7:
			Name: c2
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: GetBezierValue:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03D402A0
		Ram Offset 0x183d414a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bparam
			Type: MagicaCloth.BezierParam
			Default Value: 
		Parameter 1:
			Name: t
			Type: System.Single
			Default Value: 
	Method: GetBezierValue:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x03D40200
		Ram Offset 0x183d41400
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sval
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: eval
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: curve
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: t
			Type: System.Single
			Default Value: 