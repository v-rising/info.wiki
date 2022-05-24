Type: ProjectM.CollisionSystem:
	Base Class: 
		Unity.Entities.ComponentSystemBase

	Interfaces:

	Field: _BuildPhysicsWorld
		Type: Unity.Physics.Systems.BuildPhysicsWorld
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _StaticBodyWorld
		Type: Unity.Physics.Systems.BuildStaticPhysicsWorld
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _BeforeCollisionBarrier
		Type: ProjectM.BeforeCollisionBarrier
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _IsServer
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x013C4E50
		Ram Offset 0x1813c5a50
		Virtual Method Slot: 5

	Method: GetCollisionWorldAndComplete:
		Accessibility: Public
		Return Type: Unity.Physics.CollisionWorld
		File Offset 0x013C4D50
		Ram Offset 0x1813c5950
		Virtual Method Slot: 65535

	Method: GetCollisionWorldAsync:
		Accessibility: Public
		Return Type: Unity.Physics.CollisionWorld
		File Offset 0x013C4DE0
		Ram Offset 0x1813c59e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collisionWorldDeps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: AddCollisionWorldDependency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013C4D20
		Ram Offset 0x1813c5920
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dependency
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 10

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 4
