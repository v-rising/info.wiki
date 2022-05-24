Type: RootMotion.FinalIK.IKSolverFullBodyBiped:
	Base Class: 
		RootMotion.FinalIK.IKSolverFullBody

	Interfaces:

	Field: rootNode
		Type: UnityEngine.Transform
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: spineStiffness
		Type: System.Single
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: pullBodyVertical
		Type: System.Single
		Offset in Defining Type: 0xDC
		Has Default: False

	Field: pullBodyHorizontal
		Type: System.Single
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: <pullBodyOffset>k__BackingField
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0xE4
		Has Default: False

	Field: offset
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0xF0
		Has Default: False

	Method: get_bodyEffector:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKEffector
		File Offset 0x037AAAE0
		Ram Offset 0x1837ab6e0
		Virtual Method Slot: 65535

	Method: get_leftShoulderEffector:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKEffector
		File Offset 0x037AACA0
		Ram Offset 0x1837ab8a0
		Virtual Method Slot: 65535

	Method: get_rightShoulderEffector:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKEffector
		File Offset 0x037AAEC0
		Ram Offset 0x1837abac0
		Virtual Method Slot: 65535

	Method: get_leftThighEffector:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKEffector
		File Offset 0x037AACE0
		Ram Offset 0x1837ab8e0
		Virtual Method Slot: 65535

	Method: get_rightThighEffector:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKEffector
		File Offset 0x037AAF00
		Ram Offset 0x1837abb00
		Virtual Method Slot: 65535

	Method: get_leftHandEffector:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKEffector
		File Offset 0x037AABE0
		Ram Offset 0x1837ab7e0
		Virtual Method Slot: 65535

	Method: get_rightHandEffector:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKEffector
		File Offset 0x037AAE00
		Ram Offset 0x1837aba00
		Virtual Method Slot: 65535

	Method: get_leftFootEffector:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKEffector
		File Offset 0x037AABA0
		Ram Offset 0x1837ab7a0
		Virtual Method Slot: 65535

	Method: get_rightFootEffector:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKEffector
		File Offset 0x037AADC0
		Ram Offset 0x1837ab9c0
		Virtual Method Slot: 65535

	Method: get_leftArmChain:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.FBIKChain
		File Offset 0x037AAB20
		Ram Offset 0x1837ab720
		Virtual Method Slot: 65535

	Method: get_rightArmChain:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.FBIKChain
		File Offset 0x037AAD40
		Ram Offset 0x1837ab940
		Virtual Method Slot: 65535

	Method: get_leftLegChain:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.FBIKChain
		File Offset 0x037AAC20
		Ram Offset 0x1837ab820
		Virtual Method Slot: 65535

	Method: get_rightLegChain:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.FBIKChain
		File Offset 0x037AAE40
		Ram Offset 0x1837aba40
		Virtual Method Slot: 65535

	Method: get_leftArmMapping:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKMappingLimb
		File Offset 0x037AAB60
		Ram Offset 0x1837ab760
		Virtual Method Slot: 65535

	Method: get_rightArmMapping:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKMappingLimb
		File Offset 0x037AAD80
		Ram Offset 0x1837ab980
		Virtual Method Slot: 65535

	Method: get_leftLegMapping:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKMappingLimb
		File Offset 0x037AAC60
		Ram Offset 0x1837ab860
		Virtual Method Slot: 65535

	Method: get_rightLegMapping:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKMappingLimb
		File Offset 0x037AAE80
		Ram Offset 0x1837aba80
		Virtual Method Slot: 65535

	Method: get_headMapping:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKMappingBone
		File Offset 0x037A7830
		Ram Offset 0x1837a8430
		Virtual Method Slot: 65535

	Method: SetChainWeights:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037A83F0
		Ram Offset 0x1837a8ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: c
			Type: RootMotion.FinalIK.FullBodyBipedChain
			Default Value: 
		Parameter 1:
			Name: pull
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: reach
			Type: System.Single
			Default Value: 0
	Method: SetEffectorWeights:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037A8460
		Ram Offset 0x1837a9060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effector
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
		Parameter 1:
			Name: positionWeight
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: rotationWeight
			Type: System.Single
			Default Value: 
	Method: GetChain:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.FBIKChain
		File Offset 0x037A7270
		Ram Offset 0x1837a7e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: c
			Type: RootMotion.FinalIK.FullBodyBipedChain
			Default Value: 
	Method: GetChain:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.FBIKChain
		File Offset 0x037A7080
		Ram Offset 0x1837a7c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effector
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
	Method: GetEffector:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKEffector
		File Offset 0x037A7340
		Ram Offset 0x1837a7f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effector
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
	Method: GetEndEffector:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKEffector
		File Offset 0x037A7550
		Ram Offset 0x1837a8150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: c
			Type: RootMotion.FinalIK.FullBodyBipedChain
			Default Value: 
	Method: GetLimbMapping:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKMappingLimb
		File Offset 0x037A7930
		Ram Offset 0x1837a8530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chain
			Type: RootMotion.FinalIK.FullBodyBipedChain
			Default Value: 
	Method: GetLimbMapping:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKMappingLimb
		File Offset 0x037A7A00
		Ram Offset 0x1837a8600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effector
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
	Method: GetSpineMapping:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKMappingSpine
		File Offset 0x007E8010
		Ram Offset 0x1807e8c10
		Virtual Method Slot: 65535

	Method: GetHeadMapping:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKMappingBone
		File Offset 0x037A7830
		Ram Offset 0x1837a8430
		Virtual Method Slot: 65535

	Method: GetBendConstraint:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKConstraintBend
		File Offset 0x037A6CE0
		Ram Offset 0x1837a78e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: limb
			Type: RootMotion.FinalIK.FullBodyBipedChain
			Default Value: 
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x037A7CA0
		Ram Offset 0x1837a88a0
		Virtual Method Slot: 4

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: SetToReferences:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037A8860
		Ram Offset 0x1837a9460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: references
			Type: RootMotion.BipedReferences
			Default Value: 
		Parameter 1:
			Name: rootNode
			Type: UnityEngine.Transform
			Default Value: 
	Method: DetectRootNodeBone:
		Accessibility: Public
		Return Type: UnityEngine.Transform
		File Offset 0x037A6880
		Ram Offset 0x1837a7480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: references
			Type: RootMotion.BipedReferences
			Default Value: 
	Method: SetLimbOrientations:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037A87F0
		Ram Offset 0x1837a93f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: o
			Type: RootMotion.BipedLimbOrientations
			Default Value: 
	Method: get_pullBodyOffset:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x037AAD20
		Ram Offset 0x1837ab920
		Virtual Method Slot: 65535

	Method: set_pullBodyOffset:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x037AAF40
		Ram Offset 0x1837abb40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Vector3
			Default Value: 
	Method: SetLimbOrientation:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x037A8510
		Ram Offset 0x1837a9110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chain
			Type: RootMotion.FinalIK.FullBodyBipedChain
			Default Value: 
		Parameter 1:
			Name: limbOrientation
			Type: RootMotion.BipedLimbOrientations/LimbOrientation
			Default Value: 
	Method: GetLeftClavicle:
		Accessibility: Private
		Return Type: UnityEngine.Transform
		File Offset 0x037A7870
		Ram Offset 0x1837a8470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: references
			Type: RootMotion.BipedReferences
			Default Value: 
	Method: GetRightClavicle:
		Accessibility: Private
		Return Type: UnityEngine.Transform
		File Offset 0x037A7BE0
		Ram Offset 0x1837a87e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: references
			Type: RootMotion.BipedReferences
			Default Value: 
	Method: Contains:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x037A67C0
		Ram Offset 0x1837a73c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: UnityEngine.Transform[]
			Default Value: 
		Parameter 1:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: ReadPose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037A8090
		Ram Offset 0x1837a8c90
		Virtual Method Slot: 12

	Method: PullBody:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x037A7E90
		Ram Offset 0x1837a8a90
		Virtual Method Slot: 65535

	Method: GetBodyOffset:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x037A6DB0
		Ram Offset 0x1837a79b0
		Virtual Method Slot: 65535

	Method: GetHandBodyPull:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x037A7620
		Ram Offset 0x1837a8220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effector
			Type: RootMotion.FinalIK.IKEffector
			Default Value: 
		Parameter 1:
			Name: arm
			Type: RootMotion.FinalIK.FBIKChain
			Default Value: 
		Parameter 2:
			Name: offset
			Type: UnityEngine.Vector3
			Default Value: 
	Method: ApplyBendConstraints:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037A6310
		Ram Offset 0x1837a6f10
		Virtual Method Slot: 14

	Method: WritePose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037AA7B0
		Ram Offset 0x1837ab3b0
		Virtual Method Slot: 15

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037AA9B0
		Ram Offset 0x1837ab5b0
		Virtual Method Slot: 65535
