Type: RootMotion.FinalIK.HitReactionVRIK:
	Base Class: 
		RootMotion.FinalIK.OffsetModifierVRIK

	Interfaces:

	Nested Types:
		RootMotion.FinalIK.HitReactionVRIK/Offset
		RootMotion.FinalIK.HitReactionVRIK/PositionOffset
		RootMotion.FinalIK.HitReactionVRIK/RotationOffset

	Field: offsetCurves
		Type: UnityEngine.AnimationCurve[]
		Offset in Defining Type: 0x30
		Has Default: False

	Field: positionOffsets
		Type: RootMotion.FinalIK.HitReactionVRIK/PositionOffset[]
		Offset in Defining Type: 0x38
		Has Default: False

	Field: rotationOffsets
		Type: RootMotion.FinalIK.HitReactionVRIK/RotationOffset[]
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnModifyOffset:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x050DAEE0
		Ram Offset 0x1850dc0e0
		Virtual Method Slot: 4

	Method: Hit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050DAC40
		Ram Offset 0x1850dbe40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collider
			Type: UnityEngine.Collider
			Default Value: 
		Parameter 1:
			Name: force
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 2:
			Name: point
			Type: UnityEngine.Vector3
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x050DAFD0
		Ram Offset 0x1850dc1d0
		Virtual Method Slot: 65535
