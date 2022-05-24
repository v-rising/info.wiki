Type: RootMotion.FinalIK.IKEffector:
	Base Class: 
		System.Object

	Interfaces:

	Field: bone
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x10
		Has Default: False

	Field: target
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x18
		Has Default: False

	Field: positionWeight
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: rotationWeight
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: position
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x28
		Has Default: False

	Field: rotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0x34
		Has Default: False

	Field: positionOffset
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x44
		Has Default: False

	Field: <isEndEffector>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x50
		Has Default: False

	Field: effectChildNodes
		Type: System.Boolean
		Offset in Defining Type: 0x51
		Has Default: False

	Field: maintainRelativePositionWeight
		Type: System.Single
		Offset in Defining Type: 0x54
		Has Default: False

	Field: childBones
		Type: UnityEngine.Transform[]
		Offset in Defining Type: 0x58
		Has Default: False

	Field: planeBone1
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x60
		Has Default: False

	Field: planeBone2
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x68
		Has Default: False

	Field: planeBone3
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x70
		Has Default: False

	Field: planeRotationOffset
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0x78
		Has Default: False

	Field: posW
		Type: System.Single
		Offset in Defining Type: 0x88
		Has Default: False

	Field: rotW
		Type: System.Single
		Offset in Defining Type: 0x8C
		Has Default: False

	Field: localPositions
		Type: UnityEngine.Vector3[]
		Offset in Defining Type: 0x90
		Has Default: False

	Field: usePlaneNodes
		Type: System.Boolean
		Offset in Defining Type: 0x98
		Has Default: False

	Field: animatedPlaneRotation
		Type: UnityEngine.Quaternion
		Offset in Defining Type: 0x9C
		Has Default: False

	Field: animatedPosition
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0xAC
		Has Default: False

	Field: firstUpdate
		Type: System.Boolean
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: chainIndex
		Type: System.Int32
		Offset in Defining Type: 0xBC
		Has Default: False

	Field: nodeIndex
		Type: System.Int32
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: plane1ChainIndex
		Type: System.Int32
		Offset in Defining Type: 0xC4
		Has Default: False

	Field: plane1NodeIndex
		Type: System.Int32
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: plane2ChainIndex
		Type: System.Int32
		Offset in Defining Type: 0xCC
		Has Default: False

	Field: plane2NodeIndex
		Type: System.Int32
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: plane3ChainIndex
		Type: System.Int32
		Offset in Defining Type: 0xD4
		Has Default: False

	Field: plane3NodeIndex
		Type: System.Int32
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: childChainIndexes
		Type: System.Int32[]
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: childNodeIndexes
		Type: System.Int32[]
		Offset in Defining Type: 0xE8
		Has Default: False

	Method: GetNode:
		Accessibility: Public
		Return Type: RootMotion.FinalIK.IKSolver/Node
		File Offset 0x039BA500
		Ram Offset 0x1839bb100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
	Method: get_isEndEffector:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0188DF10
		Ram Offset 0x18188eb10
		Virtual Method Slot: 65535

	Method: set_isEndEffector:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02A3D7F0
		Ram Offset 0x182a3e3f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: PinToBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039BBAB0
		Ram Offset 0x1839bc6b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: positionWeight
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: rotationWeight
			Type: System.Single
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039BC130
		Ram Offset 0x1839bcd30
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039BC280
		Ram Offset 0x1839bce80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bone
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: childBones
			Type: UnityEngine.Transform[]
			Default Value: 
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x039BAFC0
		Ram Offset 0x1839bbbc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolver
			Default Value: 
		Parameter 1:
			Name: message
			Type: System.String
			Default Value: 
	Method: Initiate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039BAC40
		Ram Offset 0x1839bb840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
	Method: ResetOffset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039BBB60
		Ram Offset 0x1839bc760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
	Method: SetToTarget:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039BBC90
		Ram Offset 0x1839bc890
		Virtual Method Slot: 65535

	Method: OnPreSolve:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039BB350
		Ram Offset 0x1839bbf50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
	Method: OnPostWrite:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039BB320
		Ram Offset 0x1839bbf20
		Virtual Method Slot: 65535

	Method: GetPlaneRotation:
		Accessibility: Private
		Return Type: UnityEngine.Quaternion
		File Offset 0x039BA570
		Ram Offset 0x1839bb170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039BBD40
		Ram Offset 0x1839bc940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
	Method: GetPosition:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x039BA770
		Ram Offset 0x1839bb370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: solver
			Type: RootMotion.FinalIK.IKSolverFullBody
			Default Value: 
		Parameter 1:
			Name: planeRotationOffset
			Type: UnityEngine.Quaternion
			Default Value: 