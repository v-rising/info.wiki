Type: MagicaCloth.ColliderCollisionConstraint:
	Base Class: 
		MagicaCloth.PhysicsManagerConstraint

	Interfaces:

	Nested Types:
		MagicaCloth.ColliderCollisionConstraint/CollisionJob

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 4

	Method: RemoveTeam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 5

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: ChangeParam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B0BA30
		Ram Offset 0x183b0cc30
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
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 6

	Method: SolverConstraint:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x03B0BA90
		Ram Offset 0x183b0cc90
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
