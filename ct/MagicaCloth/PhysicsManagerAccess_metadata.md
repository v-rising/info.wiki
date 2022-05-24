Type: MagicaCloth.PhysicsManagerAccess:
	Base Class: 
		System.Object

	Interfaces:
		System.IDisposable

	Field: manager
		Type: MagicaCloth.MagicaPhysicsManager
		Offset in Defining Type: 0x10
		Has Default: False

	Method: get_UpdateTime:
		Accessibility: Public
		Return Type: MagicaCloth.UpdateTimeManager
		File Offset 0x00D85D10
		Ram Offset 0x180d86f10
		Virtual Method Slot: 65535

	Method: get_Particle:
		Accessibility: Family
		Return Type: MagicaCloth.PhysicsManagerParticleData
		File Offset 0x036C6CB0
		Ram Offset 0x1836c7eb0
		Virtual Method Slot: 65535

	Method: get_Bone:
		Accessibility: Family
		Return Type: MagicaCloth.PhysicsManagerBoneData
		File Offset 0x036C6C30
		Ram Offset 0x1836c7e30
		Virtual Method Slot: 65535

	Method: get_Mesh:
		Accessibility: Family
		Return Type: MagicaCloth.PhysicsManagerMeshData
		File Offset 0x036C6C90
		Ram Offset 0x1836c7e90
		Virtual Method Slot: 65535

	Method: get_Team:
		Accessibility: Family
		Return Type: MagicaCloth.PhysicsManagerTeamData
		File Offset 0x036C6CD0
		Ram Offset 0x1836c7ed0
		Virtual Method Slot: 65535

	Method: get_Wind:
		Accessibility: Family
		Return Type: MagicaCloth.PhysicsManagerWindData
		File Offset 0x036C6CF0
		Ram Offset 0x1836c7ef0
		Virtual Method Slot: 65535

	Method: get_Component:
		Accessibility: Family
		Return Type: MagicaCloth.PhysicsManagerComponent
		File Offset 0x036C6C50
		Ram Offset 0x1836c7e50
		Virtual Method Slot: 65535

	Method: get_Compute:
		Accessibility: Family
		Return Type: MagicaCloth.PhysicsManagerCompute
		File Offset 0x036C6C70
		Ram Offset 0x1836c7e70
		Virtual Method Slot: 65535

	Method: SetParent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81A60
		Ram Offset 0x180c82c60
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
		Virtual Method Slot: 5

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 6

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 65535
