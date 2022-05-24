Type: EntityCommandBufferSafe:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IDisposable

	Nested Types:
		EntityCommandBufferSafe/ParallelWriter

	Field: Unsafe
		Type: Unity.Entities.EntityCommandBuffer
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020064A0
		Ram Offset 0x1820070a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: label
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00520D60
		Ram Offset 0x180521960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: Unity.Entities.EntityCommandBuffer
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02006330
		Ram Offset 0x182006f30
		Virtual Method Slot: 4

	Method: AssertEntitySpawnedWithinECB:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x020061F0
		Ram Offset 0x182006df0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: CreateEntity:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x020062D0
		Ram Offset 0x182006ed0
		Virtual Method Slot: 65535

	Method: CreateEntity:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x020062C0
		Ram Offset 0x182006ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: archetype
			Type: Unity.Entities.EntityArchetype
			Default Value: 
	Method: Instantiate:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02006340
		Ram Offset 0x182006f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: Unity.Entities.Entity
			Default Value: 
	Method: DestroyEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020062E0
		Ram Offset 0x182006ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: Unity.Entities.Entity
			Default Value: 
	Method: AddBuffer:
		Accessibility: Public
		Return Type: Unity.Entities.DynamicBuffer`1<T>
		File Offset 0x00A5C710
		Ram Offset 0x180a5d310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SetBuffer:
		Accessibility: Public
		Return Type: Unity.Entities.DynamicBuffer`1<T>
		File Offset 0x00A5F2A0
		Ram Offset 0x180a5fea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: Unity.Entities.Entity
			Default Value: 
	Method: AppendToBuffer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00A5F050
		Ram Offset 0x180a5fc50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: element
			Type: T
			Default Value: 
	Method: AddComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00A5CA20
		Ram Offset 0x180a5d620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: component
			Type: T
			Default Value: 
	Method: AddComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00A5CC80
		Ram Offset 0x180a5d880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: Unity.Entities.Entity
			Default Value: 
	Method: AddComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02006120
		Ram Offset 0x182006d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: componentType
			Type: Unity.Entities.ComponentType
			Default Value: 
	Method: AddComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020060A0
		Ram Offset 0x182006ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: componentTypes
			Type: Unity.Entities.ComponentTypes
			Default Value: 
	Method: SetComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00A5F5B0
		Ram Offset 0x180a601b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: component
			Type: T
			Default Value: 
	Method: RemoveComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00A5F220
		Ram Offset 0x180a5fe20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: Unity.Entities.Entity
			Default Value: 
	Method: RemoveComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x020063E0
		Ram Offset 0x182006fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: componentType
			Type: Unity.Entities.ComponentType
			Default Value: 
	Method: RemoveComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02006420
		Ram Offset 0x182007020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: componentTypes
			Type: Unity.Entities.ComponentTypes
			Default Value: 
	Method: RemoveComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02006380
		Ram Offset 0x182006f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityQuery
			Type: Unity.Entities.EntityQuery
			Default Value: 
		Parameter 1:
			Name: componentTypes
			Type: Unity.Entities.ComponentTypes
			Default Value: 
	Method: AddComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02006080
		Ram Offset 0x182006c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityQuery
			Type: Unity.Entities.EntityQuery
			Default Value: 
		Parameter 1:
			Name: componentType
			Type: Unity.Entities.ComponentType
			Default Value: 
	Method: AddComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02006160
		Ram Offset 0x182006d60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityQuery
			Type: Unity.Entities.EntityQuery
			Default Value: 
		Parameter 1:
			Name: types
			Type: Unity.Entities.ComponentTypes
			Default Value: 
	Method: AddComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00A5E930
		Ram Offset 0x180a5f530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityQuery
			Type: Unity.Entities.EntityQuery
			Default Value: 
	Method: RemoveComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02006360
		Ram Offset 0x182006f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityQuery
			Type: Unity.Entities.EntityQuery
			Default Value: 
		Parameter 1:
			Name: componentType
			Type: Unity.Entities.ComponentType
			Default Value: 
	Method: RemoveComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00A5F270
		Ram Offset 0x180a5fe70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityQuery
			Type: Unity.Entities.EntityQuery
			Default Value: 
	Method: DestroyEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02006310
		Ram Offset 0x182006f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityQuery
			Type: Unity.Entities.EntityQuery
			Default Value: 
	Method: AddSharedComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: component
			Type: T
			Default Value: 
	Method: AddSharedComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityQuery
			Type: Unity.Entities.EntityQuery
			Default Value: 
		Parameter 1:
			Name: component
			Type: T
			Default Value: 
	Method: SetSharedComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: component
			Type: T
			Default Value: 
	Method: Playback:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02006350
		Ram Offset 0x182006f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mgr
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: Playback:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02006350
		Ram Offset 0x182006f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mgr
			Type: Unity.Entities.ExclusiveEntityTransaction
			Default Value: 
	Method: AsParallelWriter:
		Accessibility: Public
		Return Type: EntityCommandBufferSafe/ParallelWriter
		File Offset 0x020061C0
		Ram Offset 0x182006dc0
		Virtual Method Slot: 65535
