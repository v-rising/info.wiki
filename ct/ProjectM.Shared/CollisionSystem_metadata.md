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
		File Offset 0x02D25AF0
		Ram Offset 0x182d26cf0
		Virtual Method Slot: 5

	Method: GetCollisionWorldAndComplete:
		Accessibility: Public
		Return Type: Unity.Physics.CollisionWorld
		File Offset 0x02D259F0
		Ram Offset 0x182d26bf0
		Virtual Method Slot: 65535

	Method: GetCollisionWorldAsync:
		Accessibility: Public
		Return Type: Unity.Physics.CollisionWorld
		File Offset 0x02D25A80
		Ram Offset 0x182d26c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collisionWorldDeps
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: AddCollisionWorldDependency:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D259C0
		Ram Offset 0x182d26bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: dependency
			Type: Unity.Jobs.JobHandle
			Default Value: 
	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 10

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 4
