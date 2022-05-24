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
		File Offset 0x02BFAD80
		Ram Offset 0x182bfbf80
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
		File Offset 0x02BFB160
		Ram Offset 0x182bfc360
		Virtual Method Slot: 13

	Method: GetBarrier:
		Accessibility: Family
		Return Type: Unity.Entities.EntityCommandBufferSystem
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 16

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01C5D330
		Ram Offset 0x181c5e530
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x017FBC50
		Ram Offset 0x1817fce50
		Virtual Method Slot: 4
