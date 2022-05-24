Type: MagicaCloth.PhysicsManagerConstraint:
	Base Class: 
		System.Object

	Interfaces:

	Field: iteration
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: <Manager>k__BackingField
		Type: MagicaCloth.MagicaPhysicsManager
		Offset in Defining Type: 0x18
		Has Default: False

	Method: get_Manager:
		Accessibility: Public
		Return Type: MagicaCloth.MagicaPhysicsManager
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: set_Manager:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C751B0
		Ram Offset 0x180c763b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.MagicaPhysicsManager
			Default Value: 
	Method: Init:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036CCFF0
		Ram Offset 0x1836ce1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: manager
			Type: MagicaCloth.MagicaPhysicsManager
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 4

	Method: RemoveTeam:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 5

		Parameter 0:
			Name: teamId
			Type: System.Int32
			Default Value: 
	Method: Release:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 6

	Method: GetIterationCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C71E00
		Ram Offset 0x180c73000
		Virtual Method Slot: 7

	Method: SolverConstraint:
		Accessibility: Public
		Return Type: Unity.Jobs.JobHandle
		File Offset 0x00000000
		Ram Offset 0x00000000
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
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01158120
		Ram Offset 0x181159320
		Virtual Method Slot: 65535
