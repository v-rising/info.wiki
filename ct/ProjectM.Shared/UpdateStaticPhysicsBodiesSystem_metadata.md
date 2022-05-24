Type: ProjectM.UpdateStaticPhysicsBodiesSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UpdateStaticPhysicsBodiesSystem/UpdateRigidBodyRegistration
		ProjectM.UpdateStaticPhysicsBodiesSystem/UpdateRigidBodies

	Field: _BuildStaticPhysicsWorld
		Type: Unity.Physics.Systems.BuildStaticPhysicsWorld
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _InvalidBodiesDebugQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ActiveBodiesQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _BodiesToUpdateQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027E2350
		Ram Offset 0x1827e3550
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027E2670
		Ram Offset 0x1827e3870
		Virtual Method Slot: 13

	Method: DebugInvalidBodies:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027E21F0
		Ram Offset 0x1827e33f0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
