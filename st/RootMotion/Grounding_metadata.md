Type: RootMotion.FinalIK.Grounding:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		RootMotion.FinalIK.Grounding/Quality
		RootMotion.FinalIK.Grounding/Leg
		RootMotion.FinalIK.Grounding/Pelvis

	Field: layers
		Type: UnityEngine.LayerMask
		Offset in Defining Type: 0x10
		Has Default: False

	Field: maxStep
		Type: System.Single
		Offset in Defining Type: 0x14
		Has Default: False

	Field: heightOffset
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: footSpeed
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: footRadius
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: footCenterOffset
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: prediction
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: footRotationWeight
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: footRotationSpeed
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: maxFootRotationAngle
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: rotateSolver
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: pelvisSpeed
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: pelvisDamper
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: lowerPelvisWeight
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: liftPelvisWeight
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: rootSphereCastRadius
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: overstepFallsDown
		Type: System.Boolean
		Offset in Defining Type: 0x50
		Has Default: False

	Field: quality
		Type: RootMotion.FinalIK.Grounding/Quality
		Offset in Defining Type: 0x54
		Has Default: False

	Field: <legs>k__BackingField
		Type: RootMotion.FinalIK.Grounding/Leg[]
		Offset in Defining Type: 0x58
		Has Default: False

	Field: <pelvis>k__BackingField
		Type: RootMotion.FinalIK.Grounding/Pelvis
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <isGrounded>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x68
		Has Default: False

	Field: <root>k__BackingField
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x70
		Has Default: False

	Field: <rootHit>k__BackingField
		Type: UnityEngine.RaycastHit
		Offset in Defining Type: 0x78
		Has Default: False

	Field: initiated
		Type: System.Boolean
		Offset in Defining Type: 0xA4
		Has Default: False

	Method: get_legs:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.Grounding/Leg[]
		File Offset 0x0087E890
		Ram Offset 0x18087f490
		Virtual Method Slot: 65535

	Method: set_legs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0087E900
		Ram Offset 0x18087f500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: RootMotion.FinalIK.Grounding/Leg[]
			Default Value: 
	Method: get_pelvis:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.Grounding/Pelvis
		File Offset 0x0010D680
		Ram Offset 0x18010e280
		Virtual Method Slot: 65535

	Method: set_pelvis:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0087E8B0
		Ram Offset 0x18087f4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: RootMotion.FinalIK.Grounding/Pelvis
			Default Value: 
	Method: get_isGrounded:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x019E3650
		Ram Offset 0x1819e4250
		Virtual Method Slot: 65535

	Method: set_isGrounded:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01EBFDD0
		Ram Offset 0x181ec09d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_root:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x007E8010
		Ram Offset 0x1807e8c10
		Virtual Method Slot: 65535

	Method: set_root:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014E88B0
		Ram Offset 0x1814e94b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Transform
			Default Value: 
	Method: get_rootHit:
		Accessibility: Public
		Return Type: UnityEngine.RaycastHit
		File Offset 0x039B5B40
		Ram Offset 0x1839b6740
		Virtual Method Slot: 65535

	Method: set_rootHit:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x039B5C70
		Ram Offset 0x1839b6870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.RaycastHit
			Default Value: 
	Method: get_rootGrounded:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x039B5AE0
		Ram Offset 0x1839b66e0
		Virtual Method Slot: 65535

	Method: GetRootHit:
		Accessibility: Public
		Return Type: UnityEngine.RaycastHit
		File Offset 0x039B4C00
		Ram Offset 0x1839b5800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: maxDistanceMlp
			Type: System.Single
			Default Value: 10
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x039B5640
		Ram Offset 0x1839b6240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: errorMessage
			Type: System.String
			Default Value: 
	Method: Initiate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039B5290
		Ram Offset 0x1839b5e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: root
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: feet
			Type: UnityEngine.Transform[]
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039B5810
		Ram Offset 0x1839b6410
		Virtual Method Slot: 65535

	Method: GetLegsPlaneNormal:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x039B4970
		Ram Offset 0x1839b5570
		Virtual Method Slot: 65535

	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039B5790
		Ram Offset 0x1839b6390
		Virtual Method Slot: 65535

	Method: LogWarning:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039B5770
		Ram Offset 0x1839b6370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: get_up:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x039B5B70
		Ram Offset 0x1839b6770
		Virtual Method Slot: 65535

	Method: GetVerticalOffset:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x039B5180
		Ram Offset 0x1839b5d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: p1
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: p2
			Type: UnityEngine.Vector3
			Default Value: 
	Method: Flatten:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x039B4770
		Ram Offset 0x1839b5370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: v
			Type: UnityEngine.Vector3
			Default Value: 
	Method: get_useRootRotation:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x039B5BE0
		Ram Offset 0x1839b67e0
		Virtual Method Slot: 65535

	Method: GetFootCenterOffset:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x039B4870
		Ram Offset 0x1839b5470
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039B5A80
		Ram Offset 0x1839b6680
		Virtual Method Slot: 65535
