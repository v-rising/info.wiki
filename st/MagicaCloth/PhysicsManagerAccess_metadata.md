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
		File Offset 0x01BF9060
		Ram Offset 0x181bf9c60
		Virtual Method Slot: 65535

	Method: get_Particle:
		Accessibility: Family
		Return Type: MagicaCloth.PhysicsManagerParticleData
		File Offset 0x01BF9020
		Ram Offset 0x181bf9c20
		Virtual Method Slot: 65535

	Method: get_Bone:
		Accessibility: Family
		Return Type: MagicaCloth.PhysicsManagerBoneData
		File Offset 0x01BF8FA0
		Ram Offset 0x181bf9ba0
		Virtual Method Slot: 65535

	Method: get_Mesh:
		Accessibility: Family
		Return Type: MagicaCloth.PhysicsManagerMeshData
		File Offset 0x01BF9000
		Ram Offset 0x181bf9c00
		Virtual Method Slot: 65535

	Method: get_Team:
		Accessibility: Family
		Return Type: MagicaCloth.PhysicsManagerTeamData
		File Offset 0x01BF9040
		Ram Offset 0x181bf9c40
		Virtual Method Slot: 65535

	Method: get_Wind:
		Accessibility: Family
		Return Type: MagicaCloth.PhysicsManagerWindData
		File Offset 0x01BF9080
		Ram Offset 0x181bf9c80
		Virtual Method Slot: 65535

	Method: get_Component:
		Accessibility: Family
		Return Type: MagicaCloth.PhysicsManagerComponent
		File Offset 0x01BF8FC0
		Ram Offset 0x181bf9bc0
		Virtual Method Slot: 65535

	Method: get_Compute:
		Accessibility: Family
		Return Type: MagicaCloth.PhysicsManagerCompute
		File Offset 0x01BF8FE0
		Ram Offset 0x181bf9be0
		Virtual Method Slot: 65535

	Method: SetParent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x006664C0
		Ram Offset 0x1806670c0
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
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
