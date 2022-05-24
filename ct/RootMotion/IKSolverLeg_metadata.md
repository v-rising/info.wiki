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
		File Offset 0x04F695E0
		Ram Offset 0x184f6a7e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: message
			Type: System.String
			Default Value: 
	Method: SetChain:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F5B010
		Ram Offset 0x184f5c210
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
		File Offset 0x04F693B0
		Ram Offset 0x184f6a5b0
		Virtual Method Slot: 6

	Method: GetPoint:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Point
		File Offset 0x04F691A0
		Ram Offset 0x184f6a3a0
		Virtual Method Slot: 7

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: StoreDefaultLocalState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F5B170
		Ram Offset 0x184f5c370
		Virtual Method Slot: 9

	Method: FixTransforms:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F5A110
		Ram Offset 0x184f5b310
		Virtual Method Slot: 8

	Method: OnInitiate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04F699E0
		Ram Offset 0x184f6abe0
		Virtual Method Slot: 10

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04F69A60
		Ram Offset 0x184f6ac60
		Virtual Method Slot: 11

	Method: Solve:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F6A090
		Ram Offset 0x184f6b290
		Virtual Method Slot: 65535

	Method: Read:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F69B70
		Ram Offset 0x184f6ad70
		Virtual Method Slot: 65535

	Method: Write:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F6A190
		Ram Offset 0x184f6b390
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F6A420
		Ram Offset 0x184f6b620
		Virtual Method Slot: 65535
