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
		File Offset 0x0387FBF0
		Ram Offset 0x1838807f0
		Virtual Method Slot: 65535

	Method: RotateShoulders:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0387FAF0
		Ram Offset 0x1838806f0
		Virtual Method Slot: 65535

	Method: RotateShoulder:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0387F610
		Ram Offset 0x183880210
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
		File Offset 0x0387F4B0
		Ram Offset 0x1838800b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chain
			Type: RootMotion.FinalIK.FullBodyBipedChain
			Default Value: 
	Method: OnDestroy:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0387F4F0
		Ram Offset 0x1838800f0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0387FCF0
		Ram Offset 0x1838808f0
		Virtual Method Slot: 65535
