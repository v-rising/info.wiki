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
		File Offset 0x04F65890
		Ram Offset 0x184f66a90
		Virtual Method Slot: 65535

	Method: get_leftShoulderEffector:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKEffector
		File Offset 0x04F65A50
		Ram Offset 0x184f66c50
		Virtual Method Slot: 65535

	Method: get_rightShoulderEffector:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKEffector
		File Offset 0x04F65C70
		Ram Offset 0x184f66e70
		Virtual Method Slot: 65535

	Method: get_leftThighEffector:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKEffector
		File Offset 0x04F65A90
		Ram Offset 0x184f66c90
		Virtual Method Slot: 65535

	Method: get_rightThighEffector:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKEffector
		File Offset 0x04F65CB0
		Ram Offset 0x184f66eb0
		Virtual Method Slot: 65535

	Method: get_leftHandEffector:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKEffector
		File Offset 0x04F65990
		Ram Offset 0x184f66b90
		Virtual Method Slot: 65535

	Method: get_rightHandEffector:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKEffector
		File Offset 0x04F65BB0
		Ram Offset 0x184f66db0
		Virtual Method Slot: 65535

	Method: get_leftFootEffector:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKEffector
		File Offset 0x04F65950
		Ram Offset 0x184f66b50
		Virtual Method Slot: 65535

	Method: get_rightFootEffector:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKEffector
		File Offset 0x04F65B70
		Ram Offset 0x184f66d70
		Virtual Method Slot: 65535

	Method: get_leftArmChain:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.FBIKChain
		File Offset 0x04F658D0
		Ram Offset 0x184f66ad0
		Virtual Method Slot: 65535

	Method: get_rightArmChain:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.FBIKChain
		File Offset 0x04F65AF0
		Ram Offset 0x184f66cf0
		Virtual Method Slot: 65535

	Method: get_leftLegChain:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.FBIKChain
		File Offset 0x04F659D0
		Ram Offset 0x184f66bd0
		Virtual Method Slot: 65535

	Method: get_rightLegChain:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.FBIKChain
		File Offset 0x04F65BF0
		Ram Offset 0x184f66df0
		Virtual Method Slot: 65535

	Method: get_leftArmMapping:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKMappingLimb
		File Offset 0x04F65910
		Ram Offset 0x184f66b10
		Virtual Method Slot: 65535

	Method: get_rightArmMapping:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKMappingLimb
		File Offset 0x04F65B30
		Ram Offset 0x184f66d30
		Virtual Method Slot: 65535

	Method: get_leftLegMapping:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKMappingLimb
		File Offset 0x04F65A10
		Ram Offset 0x184f66c10
		Virtual Method Slot: 65535

	Method: get_rightLegMapping:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKMappingLimb
		File Offset 0x04F65C30
		Ram Offset 0x184f66e30
		Virtual Method Slot: 65535

	Method: get_headMapping:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKMappingBone
		File Offset 0x04F625E0
		Ram Offset 0x184f637e0
		Virtual Method Slot: 65535

	Method: SetChainWeights:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F631A0
		Ram Offset 0x184f643a0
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
		File Offset 0x04F63210
		Ram Offset 0x184f64410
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
		File Offset 0x04F62020
		Ram Offset 0x184f63220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: c
			Type: RootMotion.FinalIK.FullBodyBipedChain
			Default Value: 
	Method: GetChain:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.FBIKChain
		File Offset 0x04F61E30
		Ram Offset 0x184f63030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effector
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
	Method: GetEffector:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKEffector
		File Offset 0x04F620F0
		Ram Offset 0x184f632f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effector
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
	Method: GetEndEffector:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKEffector
		File Offset 0x04F62300
		Ram Offset 0x184f63500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: c
			Type: RootMotion.FinalIK.FullBodyBipedChain
			Default Value: 
	Method: GetLimbMapping:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKMappingLimb
		File Offset 0x04F626E0
		Ram Offset 0x184f638e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: chain
			Type: RootMotion.FinalIK.FullBodyBipedChain
			Default Value: 
	Method: GetLimbMapping:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKMappingLimb
		File Offset 0x04F627B0
		Ram Offset 0x184f639b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: effector
			Type: RootMotion.FinalIK.FullBodyBipedEffector
			Default Value: 
	Method: GetSpineMapping:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKMappingSpine
		File Offset 0x00C71E50
		Ram Offset 0x180c73050
		Virtual Method Slot: 65535

	Method: GetHeadMapping:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKMappingBone
		File Offset 0x04F625E0
		Ram Offset 0x184f637e0
		Virtual Method Slot: 65535

	Method: GetBendConstraint:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKConstraintBend
		File Offset 0x04F61A90
		Ram Offset 0x184f62c90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: limb
			Type: RootMotion.FinalIK.FullBodyBipedChain
			Default Value: 
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F62A50
		Ram Offset 0x184f63c50
		Virtual Method Slot: 4

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: SetToReferences:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F63610
		Ram Offset 0x184f64810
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
		File Offset 0x04F61630
		Ram Offset 0x184f62830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: references
			Type: RootMotion.BipedReferences
			Default Value: 
	Method: SetLimbOrientations:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F635A0
		Ram Offset 0x184f647a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: o
			Type: RootMotion.BipedLimbOrientations
			Default Value: 
	Method: get_pullBodyOffset:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x04F65AD0
		Ram Offset 0x184f66cd0
		Virtual Method Slot: 65535

	Method: set_pullBodyOffset:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F65CF0
		Ram Offset 0x184f66ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.Vector3
			Default Value: 
	Method: SetLimbOrientation:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F632C0
		Ram Offset 0x184f644c0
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
		File Offset 0x04F62620
		Ram Offset 0x184f63820
		Virtual Method Slot: 65535

		Parameter 0:
			Name: references
			Type: RootMotion.BipedReferences
			Default Value: 
	Method: GetRightClavicle:
		Accessibility: Private
		Return Type: UnityEngine.Transform
		File Offset 0x04F62990
		Ram Offset 0x184f63b90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: references
			Type: RootMotion.BipedReferences
			Default Value: 
	Method: Contains:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04F61570
		Ram Offset 0x184f62770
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
		File Offset 0x04F62E40
		Ram Offset 0x184f64040
		Virtual Method Slot: 12

	Method: PullBody:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F62C40
		Ram Offset 0x184f63e40
		Virtual Method Slot: 65535

	Method: GetBodyOffset:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x04F61B60
		Ram Offset 0x184f62d60
		Virtual Method Slot: 65535

	Method: GetHandBodyPull:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x04F623D0
		Ram Offset 0x184f635d0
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
		File Offset 0x04F610C0
		Ram Offset 0x184f622c0
		Virtual Method Slot: 14

	Method: WritePose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04F65560
		Ram Offset 0x184f66760
		Virtual Method Slot: 15

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F65760
		Ram Offset 0x184f66960
		Virtual Method Slot: 65535
