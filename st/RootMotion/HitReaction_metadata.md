Type: RootMotion.FinalIK.HitReaction:
	Base Class: 
		RootMotion.FinalIK.OffsetModifier

	Interfaces:

	Nested Types:
		RootMotion.FinalIK.HitReaction/HitPoint
		RootMotion.FinalIK.HitReaction/HitPointEffector
		RootMotion.FinalIK.HitReaction/HitPointBone

	Field: effectorHitPoints
		Type: RootMotion.FinalIK.HitReaction/HitPointEffector[]
		Offset in Defining Type: 0x30
		Has Default: False

	Field: boneHitPoints
		Type: RootMotion.FinalIK.HitReaction/HitPointBone[]
		Offset in Defining Type: 0x38
		Has Default: False

	Method: get_inProgress:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x039B7C10
		Ram Offset 0x1839b8810
		Virtual Method Slot: 65535

	Method: OnModifyOffset:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x039B7B10
		Ram Offset 0x1839b8710
		Virtual Method Slot: 4

	Method: Hit:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039B7880
		Ram Offset 0x1839b8480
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
		File Offset 0x039B7870
		Ram Offset 0x1839b8470
		Virtual Method Slot: 65535
