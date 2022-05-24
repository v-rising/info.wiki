Type: RootMotion.FinalIK.RotationLimitPolygonal:
	Base Class: 
		RootMotion.FinalIK.RotationLimit

	Interfaces:

	Nested Types:
		RootMotion.FinalIK.RotationLimitPolygonal/ReachCone
		RootMotion.FinalIK.RotationLimitPolygonal/LimitPoint

	Field: twistLimit
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: smoothIterations
		Type: System.Int32
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: points
		Type: RootMotion.FinalIK.RotationLimitPolygonal/LimitPoint[]
		Offset in Defining Type: 0x40
		Has Default: False

	Field: P
		Type: UnityEngine.Vector3[]
		Offset in Defining Type: 0x48
		Has Default: False

	Field: reachCones
		Type: RootMotion.FinalIK.RotationLimitPolygonal/ReachCone[]
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OpenUserManual:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF2E60
		Ram Offset 0x184ff4060
		Virtual Method Slot: 65535

	Method: OpenScriptReference:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF2E20
		Ram Offset 0x184ff4020
		Virtual Method Slot: 65535

	Method: SupportGroup:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF3FF0
		Ram Offset 0x184ff51f0
		Virtual Method Slot: 65535

	Method: ASThread:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF2220
		Ram Offset 0x184ff3420
		Virtual Method Slot: 65535

	Method: SetLimitPoints:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FF3430
		Ram Offset 0x184ff4630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: points
			Type: RootMotion.FinalIK.RotationLimitPolygonal/LimitPoint[]
			Default Value: 
	Method: LimitRotation:
		Accessibility: Family
		Return Type: UnityEngine.Quaternion
		File Offset 0x04FF2A10
		Ram Offset 0x184ff3c10
		Virtual Method Slot: 4

		Parameter 0:
			Name: rotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF3CF0
		Ram Offset 0x184ff4ef0
		Virtual Method Slot: 65535

	Method: ResetToDefault:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FF2FB0
		Ram Offset 0x184ff41b0
		Virtual Method Slot: 65535

	Method: BuildReachCones:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FF2260
		Ram Offset 0x184ff3460
		Virtual Method Slot: 65535

	Method: SmoothPoints:
		Accessibility: Private
		Return Type: UnityEngine.Vector3[]
		File Offset 0x04FF34C0
		Ram Offset 0x184ff46c0
		Virtual Method Slot: 65535

	Method: GetScalar:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x04FF29C0
		Ram Offset 0x184ff3bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: k
			Type: System.Int32
			Default Value: 
	Method: PointToTangentPlane:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x04FF2EA0
		Ram Offset 0x184ff40a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: r
			Type: System.Single
			Default Value: 
	Method: TangentPointToSphere:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x04FF4030
		Ram Offset 0x184ff5230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: q
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: r
			Type: System.Single
			Default Value: 
	Method: LimitSwing:
		Accessibility: Private
		Return Type: UnityEngine.Quaternion
		File Offset 0x04FF2B00
		Ram Offset 0x184ff3d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rotation
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: GetReachCone:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x04FF2820
		Ram Offset 0x184ff3a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: L
			Type: UnityEngine.Vector3
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FF4190
		Ram Offset 0x184ff5390
		Virtual Method Slot: 65535
