Type: ProjectM.EntityUpdateEventSystem`2:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _Barrier
		Type: Unity.Entities.EntityCommandBufferSystem
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _UpdatedQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _UpdatedEventArchetype
		Type: Unity.Entities.EntityArchetype
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _EnableDebugLogs
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _DebugSystemName
		Type: Unity.Collections.FixedString32
		Offset in Defining Type: 0x0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010B78C0
		Ram Offset 0x1810b84c0
		Virtual Method Slot: 5

	Method: MakeEnabledQuery:
		Accessibility: Family
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 14

		Parameter 0:
			Name: componentTypes
			Type: Unity.Entities.ComponentType[]
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010B8040
		Ram Offset 0x1810b8c40
		Virtual Method Slot: 13

	Method: GetBarrier:
		Accessibility: Family
		Return Type: Unity.Entities.EntityCommandBufferSystem
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 15

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010B78A0
		Ram Offset 0x1810b84a0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x004C5330
		Ram Offset 0x1804c5f30
		Virtual Method Slot: 4
