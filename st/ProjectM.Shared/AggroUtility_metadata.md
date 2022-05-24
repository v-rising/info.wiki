Type: ProjectM.AggroUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: Add:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00FAE3C0
		Ram Offset 0x180faefc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer>
			Default Value: 
		Parameter 1:
			Name: producer
			Type: Unity.Entities.Entity
			Default Value: 
	Method: AddAssumeNew:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00FAE290
		Ram Offset 0x180faee90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer>
			Default Value: 
		Parameter 1:
			Name: producer
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetIndexOf:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FAF6A0
		Ram Offset 0x180fb02a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer>
			Default Value: 
		Parameter 1:
			Name: producer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: result
			Type: System.Int32
			Default Value: 
	Method: Contains:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FAEB80
		Ram Offset 0x180faf780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer>
			Default Value: 
		Parameter 1:
			Name: producer
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ContainsExcludeNonAggroable:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FAE840
		Ram Offset 0x180faf440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer>
			Default Value: 
		Parameter 1:
			Name: producer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: getAggroable
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.Aggroable>
			Default Value: 
	Method: ContainsExcludeNonAggroable:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FAE9E0
		Ram Offset 0x180faf5e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer>
			Default Value: 
		Parameter 1:
			Name: producer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: Accumulate:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00FAE120
		Ram Offset 0x180faed20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AlertBuffer>
			Default Value: 
		Parameter 1:
			Name: producer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Single
			Default Value: 
	Method: Set:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FAF400
		Ram Offset 0x180fb0000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AlertBuffer>
			Default Value: 
		Parameter 1:
			Name: producer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Single
			Default Value: 
	Method: Add:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FAE540
		Ram Offset 0x180faf140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AlertBuffer>
			Default Value: 
		Parameter 1:
			Name: producer
			Type: Unity.Entities.Entity
			Default Value: 
	Method: AddAssumeNew:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FAE350
		Ram Offset 0x180faef50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AlertBuffer>
			Default Value: 
		Parameter 1:
			Name: producer
			Type: Unity.Entities.Entity
			Default Value: 
	Method: Contains:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FAEC60
		Ram Offset 0x180faf860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AlertBuffer>
			Default Value: 
		Parameter 1:
			Name: producer
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SetIfLower:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FAF150
		Ram Offset 0x180fafd50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AlertBuffer>
			Default Value: 
		Parameter 1:
			Name: producer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Single
			Default Value: 
	Method: SetIfNew:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FAF2C0
		Ram Offset 0x180fafec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AlertBuffer>
			Default Value: 
		Parameter 1:
			Name: producer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Single
			Default Value: 
	Method: Decay:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FAEF80
		Ram Offset 0x180fafb80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AlertBuffer>
			Default Value: 
		Parameter 1:
			Name: entities
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Single
			Default Value: 
	Method: ClearAggro:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FAE750
		Ram Offset 0x180faf350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: aggroConsumer
			Type: ProjectM.AggroConsumer
			Default Value: 
		Parameter 1:
			Name: aggroBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer>
			Default Value: 
		Parameter 2:
			Name: alertBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AlertBuffer>
			Default Value: 
	Method: CopyAggro:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FAEEB0
		Ram Offset 0x180fafab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromAggroBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer>
			Default Value: 
		Parameter 1:
			Name: toAggroBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer>
			Default Value: 
	Method: CopyAggro:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FAED30
		Ram Offset 0x180faf930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromAggroBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer>
			Default Value: 
		Parameter 1:
			Name: toAggroBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer>
			Default Value: 
		Parameter 2:
			Name: toEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: teamChecker
			Type: ProjectM.TeamChecker
			Default Value: 
	Method: TooFarFromPreCombatPosition:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FAF550
		Ram Offset 0x180fb0150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: aggroConsumer
			Type: ProjectM.AggroConsumer
			Default Value: 
		Parameter 1:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: TryFindExternalElementIndex:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FAF5D0
		Ram Offset 0x180fb01d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.ExternalAggroBufferElement>
			Default Value: 
		Parameter 1:
			Name: source
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: result
			Type: System.Int32
			Default Value: 
	Method: CleanupExternalAggroBuffer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FAE660
		Ram Offset 0x180faf260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: externalAggroBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.ExternalAggroBufferElement>
			Default Value: 
		Parameter 1:
			Name: game
			Type: ProjectM.Scripting.ServerGameManager
			Default Value: 