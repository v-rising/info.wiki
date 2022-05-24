Type: ProjectM.Shared.Systems.PhysicsBugfixSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _Collider
		Type: Unity.Entities.BlobAssetReference`1<Unity.Physics.Collider>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Entity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x20
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F9C080
		Ram Offset 0x180f9cc80
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F9C3D0
		Ram Offset 0x180f9cfd0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 13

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
