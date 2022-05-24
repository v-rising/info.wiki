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
		File Offset 0x03B6A630
		Ram Offset 0x183b6b830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: label
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0187ACD0
		Ram Offset 0x18187bed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: Unity.Entities.EntityCommandBuffer
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B6A4C0
		Ram Offset 0x183b6b6c0
		Virtual Method Slot: 4

	Method: AssertEntitySpawnedWithinECB:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03B6A380
		Ram Offset 0x183b6b580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: CreateEntity:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x03B6A460
		Ram Offset 0x183b6b660
		Virtual Method Slot: 65535

	Method: CreateEntity:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x03B6A450
		Ram Offset 0x183b6b650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: archetype
			Type: Unity.Entities.EntityArchetype
			Default Value: 
	Method: Instantiate:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x03B6A4D0
		Ram Offset 0x183b6b6d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: Unity.Entities.Entity
			Default Value: 
	Method: DestroyEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B6A470
		Ram Offset 0x183b6b670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: Unity.Entities.Entity
			Default Value: 
	Method: AddBuffer:
		Accessibility: Public
		Return Type: Unity.Entities.DynamicBuffer`1<T>
		File Offset 0x01FDBDC0
		Ram Offset 0x181fdcfc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SetBuffer:
		Accessibility: Public
		Return Type: Unity.Entities.DynamicBuffer`1<T>
		File Offset 0x01FDE950
		Ram Offset 0x181fdfb50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: Unity.Entities.Entity
			Default Value: 
	Method: AppendToBuffer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FDE700
		Ram Offset 0x181fdf900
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
		File Offset 0x01FDC0D0
		Ram Offset 0x181fdd2d0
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
		File Offset 0x01FDC330
		Ram Offset 0x181fdd530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: Unity.Entities.Entity
			Default Value: 
	Method: AddComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B6A2B0
		Ram Offset 0x183b6b4b0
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
		File Offset 0x03B6A230
		Ram Offset 0x183b6b430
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
		File Offset 0x01FDEC60
		Ram Offset 0x181fdfe60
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
		File Offset 0x01FDE8D0
		Ram Offset 0x181fdfad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: e
			Type: Unity.Entities.Entity
			Default Value: 
	Method: RemoveComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B6A570
		Ram Offset 0x183b6b770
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
		File Offset 0x03B6A5B0
		Ram Offset 0x183b6b7b0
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
		File Offset 0x03B6A510
		Ram Offset 0x183b6b710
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
		File Offset 0x03B6A210
		Ram Offset 0x183b6b410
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
		File Offset 0x03B6A2F0
		Ram Offset 0x183b6b4f0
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
		File Offset 0x01FDDFE0
		Ram Offset 0x181fdf1e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityQuery
			Type: Unity.Entities.EntityQuery
			Default Value: 
	Method: RemoveComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B6A4F0
		Ram Offset 0x183b6b6f0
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
		File Offset 0x01FDE920
		Ram Offset 0x181fdfb20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityQuery
			Type: Unity.Entities.EntityQuery
			Default Value: 
	Method: DestroyEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B6A4A0
		Ram Offset 0x183b6b6a0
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
		File Offset 0x03B6A4E0
		Ram Offset 0x183b6b6e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mgr
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: Playback:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B6A4E0
		Ram Offset 0x183b6b6e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mgr
			Type: Unity.Entities.ExclusiveEntityTransaction
			Default Value: 
	Method: AsParallelWriter:
		Accessibility: Public
		Return Type: EntityCommandBufferSafe/ParallelWriter
		File Offset 0x03B6A350
		Ram Offset 0x183b6b550
		Virtual Method Slot: 65535
