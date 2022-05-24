Type: ProjectM.AggroUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: Add:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x027AAC40
		Ram Offset 0x1827abe40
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
		File Offset 0x027AAB10
		Ram Offset 0x1827abd10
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
		File Offset 0x027ABF20
		Ram Offset 0x1827ad120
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
		File Offset 0x027AB400
		Ram Offset 0x1827ac600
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
		File Offset 0x027AB0C0
		Ram Offset 0x1827ac2c0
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
		File Offset 0x027AB260
		Ram Offset 0x1827ac460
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
		File Offset 0x027AA9A0
		Ram Offset 0x1827abba0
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
		File Offset 0x027ABC80
		Ram Offset 0x1827ace80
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
		File Offset 0x027AADC0
		Ram Offset 0x1827abfc0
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
		File Offset 0x027AABD0
		Ram Offset 0x1827abdd0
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
		File Offset 0x027AB4E0
		Ram Offset 0x1827ac6e0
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
		File Offset 0x027AB9D0
		Ram Offset 0x1827acbd0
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
		File Offset 0x027ABB40
		Ram Offset 0x1827acd40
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
		File Offset 0x027AB800
		Ram Offset 0x1827aca00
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
		File Offset 0x027AAFD0
		Ram Offset 0x1827ac1d0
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
		File Offset 0x027AB730
		Ram Offset 0x1827ac930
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
		File Offset 0x027AB5B0
		Ram Offset 0x1827ac7b0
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
		File Offset 0x027ABDD0
		Ram Offset 0x1827acfd0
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
		File Offset 0x027ABE50
		Ram Offset 0x1827ad050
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
		File Offset 0x027AAEE0
		Ram Offset 0x1827ac0e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: externalAggroBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.ExternalAggroBufferElement>
			Default Value: 
		Parameter 1:
			Name: game
			Type: ProjectM.Scripting.ServerGameManager
			Default Value: 