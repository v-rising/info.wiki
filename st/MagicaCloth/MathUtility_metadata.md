Type: MagicaCloth.MathUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: Clamp1:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x021F4C30
		Ram Offset 0x1821f5830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: System.Single
			Default Value: 
	Method: Clamp01:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0051B760
		Ram Offset 0x18051c360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: a
			Type: System.Single
			Default Value: 
	Method: Project:
		Accessibility: Public
		Return Type: Unity.Mathematics.float3
		File Offset 0x021FAC70
		Ram Offset 0x1821fb870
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
		File Offset 0x021F49E0
		Ram Offset 0x1821f55e0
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
		File Offset 0x02076B40
		Ram Offset 0x182077740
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
		File Offset 0x021F53F0
		Ram Offset 0x1821f5ff0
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
		File Offset 0x021F5280
		Ram Offset 0x1821f5e80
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
		File Offset 0x021F4C80
		Ram Offset 0x1821f5880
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
		File Offset 0x021F6410
		Ram Offset 0x1821f7010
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
		File Offset 0x021F6850
		Ram Offset 0x1821f7450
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
		File Offset 0x02076A30
		Ram Offset 0x182077630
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
		File Offset 0x021F5100
		Ram Offset 0x1821f5d00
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
		File Offset 0x021F5510
		Ram Offset 0x1821f6110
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
		File Offset 0x01BEE150
		Ram Offset 0x181beed50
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
		File Offset 0x02076EA0
		Ram Offset 0x182077aa0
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
		File Offset 0x02076CA0
		Ram Offset 0x1820778a0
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
		File Offset 0x021F8D80
		Ram Offset 0x1821f9980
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
		File Offset 0x021F83F0
		Ram Offset 0x1821f8ff0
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
		File Offset 0x021F8590
		Ram Offset 0x1821f9190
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
		File Offset 0x021F8B60
		Ram Offset 0x1821f9760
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
		File Offset 0x021F7D30
		Ram Offset 0x1821f8930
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
		File Offset 0x021F85F0
		Ram Offset 0x1821f91f0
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
		File Offset 0x021F7090
		Ram Offset 0x1821f7c90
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
		File Offset 0x021F7230
		Ram Offset 0x1821f7e30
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
		File Offset 0x021F75D0
		Ram Offset 0x1821f81d0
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
		File Offset 0x021F6BC0
		Ram Offset 0x1821f77c0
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
		File Offset 0x021FA2E0
		Ram Offset 0x1821faee0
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
		File Offset 0x021F98C0
		Ram Offset 0x1821fa4c0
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
		File Offset 0x021F8F30
		Ram Offset 0x1821f9b30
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
		File Offset 0x021F5E00
		Ram Offset 0x1821f6a00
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
		File Offset 0x021F5CF0
		Ram Offset 0x1821f68f0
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
		File Offset 0x021F5B90
		Ram Offset 0x1821f6790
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
		File Offset 0x021F7FF0
		Ram Offset 0x1821f8bf0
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
		File Offset 0x021F5600
		Ram Offset 0x1821f6200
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
		File Offset 0x021F6AE0
		Ram Offset 0x1821f76e0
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
		File Offset 0x021F6A40
		Ram Offset 0x1821f7640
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