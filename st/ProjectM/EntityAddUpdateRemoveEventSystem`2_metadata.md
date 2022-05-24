Type: ProjectM.EntityAddUpdateRemoveEventSystem`2:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.EntityAddUpdateRemoveEventSystem`2/EntityEvent
		ProjectM.EntityAddUpdateRemoveEventSystem`2/AddedEvent
		ProjectM.EntityAddUpdateRemoveEventSystem`2/UpdatedEvent
		ProjectM.EntityAddUpdateRemoveEventSystem`2/RemovedEvent
		ProjectM.EntityAddUpdateRemoveEventSystem`2/EventData

	Field: _Barrier
		Type: Unity.Entities.EntityCommandBufferSystem
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _AddedQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _RemovedQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _LastFrameEventsQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _AddedEventArchetype
		Type: Unity.Entities.EntityArchetype
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _RemovedEventArchetype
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
		File Offset 0x010B6A10
		Ram Offset 0x1810b7610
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
	Method: MakeRemovedQuery:
		Accessibility: Family
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 15

		Parameter 0:
			Name: componentTypes
			Type: Unity.Entities.ComponentType[]
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x010B6DF0
		Ram Offset 0x1810b79f0
		Virtual Method Slot: 13

	Method: GetBarrier:
		Accessibility: Family
		Return Type: Unity.Entities.EntityCommandBufferSystem
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 16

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
