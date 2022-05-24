Type: MagicaCloth.ClampPositionConstraint:
	Base Class: 
		MagicaCloth.PhysicsManagerConstraint

	Interfaces:

	Nested Types:
		MagicaCloth.ClampPositionConstraint/GroupData
		MagicaCloth.ClampPositionConstraint/ClampPositionJob

	Field: groupList
		Type: MagicaCloth.FixedNativeList`1<MagicaCloth.ClampPositionConstraint/GroupData>
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C60A50
		Ram Offset 0x183c61c50
		Virtual Method Slot: 4

	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C60AC0
		Ram Offset 0x183c61cc0
		Virtual Method Slot: 6

	Method: AddGroup:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C606A0
		Ram Offset 0x183c618a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: active
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: limitLength
			Type: MagicaCloth.BezierParam
			Default Value: 
		Parameter 3:
			Name: axisRatio
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: velocityInfluence
			Type: System.Single
			Default Value: 
	Method: RemoveTeam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C60B10
		Ram Offset 0x183c61d10
		Virtual Method Slot: 5

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: ChangeParam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C60810
		Ram Offset 0x183c61a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: active
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: limitLength
			Type: MagicaCloth.BezierParam
			Default Value: 
		Parameter 3:
			Name: axisRatio
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: velocityInfluence
			Type: System.Single
			Default Value: 
	Method: SolverConstraint:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x03C60C60
		Ram Offset 0x183c61e60
		Virtual Method Slot: 8

		Parameter 0:
			Name: runCount
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: dtime
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: updatePower
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: iteration
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: jobHandle
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036163E0
		Ram Offset 0x1836175e0
		Virtual Method Slot: 65535
