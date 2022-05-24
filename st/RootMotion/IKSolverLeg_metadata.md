Type: RootMotion.FinalIK.IKSolverLeg:
	Base Class: 
		RootMotion.FinalIK.IKSolver

	Interfaces:

	Field: IKRotationWeight
		Type: System.Single
		Offset in Defining Type: 0x58
		Has Default: False

	Field: IKRotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: pelvis
		Type: RootMotion.FinalIK.IKSolver/Point
		Offset in Defining Type: 0x70
		Has Default: False

	Field: thigh
		Type: RootMotion.FinalIK.IKSolver/Point
		Offset in Defining Type: 0x78
		Has Default: False

	Field: calf
		Type: RootMotion.FinalIK.IKSolver/Point
		Offset in Defining Type: 0x80
		Has Default: False

	Field: foot
		Type: RootMotion.FinalIK.IKSolver/Point
		Offset in Defining Type: 0x88
		Has Default: False

	Field: toe
		Type: RootMotion.FinalIK.IKSolver/Point
		Offset in Defining Type: 0x90
		Has Default: False

	Field: leg
		Type: RootMotion.FinalIK.IKSolverVR/Leg
		Offset in Defining Type: 0x98
		Has Default: False

	Field: heelOffset
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: positions
		Type: UnityEngine.Vector3[]
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: rotations
		Type: UnityEngine.Quaternion[]
		Offset in Defining Type: 0xB8
		Has Default: False

	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x037AE830
		Ram Offset 0x1837af430
		Virtual Method Slot: 4

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: SetChain:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x037A0260
		Ram Offset 0x1837a0e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pelvis
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: thigh
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 2:
			Name: calf
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 3:
			Name: foot
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 4:
			Name: toe
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 5:
			Name: root
			Type: UnityEngine.Transform
			Default Value: 
	Method: GetPoints:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Point[]
		File Offset 0x037AE600
		Ram Offset 0x1837af200
		Virtual Method Slot: 6

	Method: GetPoint:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Point
		File Offset 0x037AE3F0
		Ram Offset 0x1837aeff0
		Virtual Method Slot: 7

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: StoreDefaultLocalState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037A03C0
		Ram Offset 0x1837a0fc0
		Virtual Method Slot: 9

	Method: FixTransforms:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0379F360
		Ram Offset 0x18379ff60
		Virtual Method Slot: 8

	Method: OnInitiate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037AEC30
		Ram Offset 0x1837af830
		Virtual Method Slot: 10

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x037AECB0
		Ram Offset 0x1837af8b0
		Virtual Method Slot: 11

	Method: Solve:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x037AF2E0
		Ram Offset 0x1837afee0
		Virtual Method Slot: 65535

	Method: Read:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x037AEDC0
		Ram Offset 0x1837af9c0
		Virtual Method Slot: 65535

	Method: Write:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x037AF3E0
		Ram Offset 0x1837affe0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x037AF670
		Ram Offset 0x1837b0270
		Virtual Method Slot: 65535
