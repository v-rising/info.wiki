Type: RootMotion.FinalIK.IKSolverArm:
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

	Field: chest
		Type: RootMotion.FinalIK.IKSolver/Point
		Offset in Defining Type: 0x70
		Has Default: False

	Field: shoulder
		Type: RootMotion.FinalIK.IKSolver/Point
		Offset in Defining Type: 0x78
		Has Default: False

	Field: upperArm
		Type: RootMotion.FinalIK.IKSolver/Point
		Offset in Defining Type: 0x80
		Has Default: False

	Field: forearm
		Type: RootMotion.FinalIK.IKSolver/Point
		Offset in Defining Type: 0x88
		Has Default: False

	Field: hand
		Type: RootMotion.FinalIK.IKSolver/Point
		Offset in Defining Type: 0x90
		Has Default: False

	Field: isLeft
		Type: System.Boolean
		Offset in Defining Type: 0x98
		Has Default: False

	Field: arm
		Type: RootMotion.FinalIK.IKSolverVR/Arm
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: positions
		Type: UnityEngine.Vector3[]
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: rotations
		Type: UnityEngine.Quaternion[]
		Offset in Defining Type: 0xB0
		Has Default: False

	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04F5A5C0
		Ram Offset 0x184f5b7c0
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
			Name: chest
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: shoulder
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 2:
			Name: upperArm
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 3:
			Name: forearm
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 4:
			Name: hand
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 5:
			Name: root
			Type: UnityEngine.Transform
			Default Value: 
	Method: GetPoints:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Point[]
		File Offset 0x04F5A390
		Ram Offset 0x184f5b590
		Virtual Method Slot: 6

	Method: GetPoint:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Point
		File Offset 0x04F5A180
		Ram Offset 0x184f5b380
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
		File Offset 0x04F5A9C0
		Ram Offset 0x184f5bbc0
		Virtual Method Slot: 10

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04F5AA40
		Ram Offset 0x184f5bc40
		Virtual Method Slot: 11

	Method: Solve:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F5B0E0
		Ram Offset 0x184f5c2e0
		Virtual Method Slot: 65535

	Method: Read:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F5AAE0
		Ram Offset 0x184f5bce0
		Virtual Method Slot: 65535

	Method: Write:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04F5B1D0
		Ram Offset 0x184f5c3d0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04F5B460
		Ram Offset 0x184f5c660
		Virtual Method Slot: 65535
