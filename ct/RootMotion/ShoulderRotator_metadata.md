Type: RootMotion.FinalIK.ShoulderRotator:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Field: weight
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: offset
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: ik
		Type: RootMotion.FinalIK.FullBodyBipedIK
		Offset in Defining Type: 0x20
		Has Default: False

	Field: skip
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF58E0
		Ram Offset 0x184ff6ae0
		Virtual Method Slot: 65535

	Method: RotateShoulders:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF57E0
		Ram Offset 0x184ff69e0
		Virtual Method Slot: 65535

	Method: RotateShoulder:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF5300
		Ram Offset 0x184ff6500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chain
			Type: RootMotion.FinalIK.FullBodyBipedChain
			Default Value: 
		Parameter 1:
			Name: weight
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: offset
			Type: System.Single
			Default Value: 
	Method: GetParentBoneMap:
		Accessibility: Private
		Return Type: RootMotion.FinalIK.IKMapping/BoneMap
		File Offset 0x04FF51A0
		Ram Offset 0x184ff63a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chain
			Type: RootMotion.FinalIK.FullBodyBipedChain
			Default Value: 
	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04FF51E0
		Ram Offset 0x184ff63e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04FF59E0
		Ram Offset 0x184ff6be0
		Virtual Method Slot: 65535
