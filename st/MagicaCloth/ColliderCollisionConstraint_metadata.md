Type: MagicaCloth.ColliderCollisionConstraint:
	Base Class: 
		MagicaCloth.PhysicsManagerConstraint

	Interfaces:

	Nested Types:
		MagicaCloth.ColliderCollisionConstraint/CollisionJob

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 4

	Method: RemoveTeam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 5

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: ChangeParam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9F1A0
		Ram Offset 0x181f9fda0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: useCollision
			Type: System.Boolean
			Default Value: 
	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 6

	Method: SolverConstraint:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x01F9F200
		Ram Offset 0x181f9fe00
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
		File Offset 0x01A85AC0
		Ram Offset 0x181a866c0
		Virtual Method Slot: 65535
