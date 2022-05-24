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
		File Offset 0x00FE5C20
		Ram Offset 0x180fe6820
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00FE5F40
		Ram Offset 0x180fe6b40
		Virtual Method Slot: 13

	Method: DebugInvalidBodies:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00FE5AC0
		Ram Offset 0x180fe66c0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
