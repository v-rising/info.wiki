Type: ProjectM.ScrollingCombatTextMessage:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Position
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x0
		Has Default: False

	Field: OverrideColor
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0xC
		Has Default: False

	Field: Value
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: OverrideLocalizedText
		Type: System.Guid
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Type
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: Source
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x30
		Has Default: False

	Field: SourceObjectType
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: BloodQuality
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Target
		Type: ProjectM.NetworkedEntity
		Offset in Defining Type: 0x44
		Has Default: False

	Field: OverrideText
		Type: Unity.Collections.FixedString512
		Offset in Defining Type: 0x50
		Has Default: False

	Field: CreateTime
		Type: System.Single
		Offset in Defining Type: 0x250
		Has Default: False

	Field: ShowForAll
		Type: System.Boolean
		Offset in Defining Type: 0x254
		Has Default: False

	Method: CreateLocal:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02EDE3A0
		Ram Offset 0x182edf5a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: sctPrefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: text
			Type: Unity.Collections.FixedString512
			Default Value: 
		Parameter 3:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: color
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 5:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 6:
			Name: value
			Type: System.Single
			Default Value: 0
		Parameter 7:
			Name: sctType
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: CreateLocal:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02EDE660
		Ram Offset 0x182edf860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: sctPrefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: text
			Type: Unity.Collections.FixedString512
			Default Value: 
		Parameter 3:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: color
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 5:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 6:
			Name: value
			Type: System.Single
			Default Value: 0
		Parameter 7:
			Name: sctType
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02EDF1E0
		Ram Offset 0x182ee03e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 2:
			Name: sctPrefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: text
			Type: ProjectM.AssetGuid
			Default Value: 
		Parameter 4:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 5:
			Name: color
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 6:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 7:
			Name: value
			Type: System.Single
			Default Value: 0
		Parameter 8:
			Name: sctType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 9:
			Name: user
			Type: Unity.Entities.Entity
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02EDE930
		Ram Offset 0x182edfb30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 2:
			Name: sctPrefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: sctType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 5:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 6:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 7:
			Name: source
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 8:
			Name: sourceObjectType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 9:
			Name: bloodQuality
			Type: System.Single
			Default Value: -1
		Parameter 10:
			Name: targetUser
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 11:
			Name: sourceUser
			Type: Unity.Entities.Entity
			Default Value: 
	Method: Create:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02EDED90
		Ram Offset 0x182edff90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: getControlledBy
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.ControlledBy>
			Default Value: 
		Parameter 2:
			Name: sctPrefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: sctType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 5:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 6:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 7:
			Name: source
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 8:
			Name: sourceObjectType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 9:
			Name: bloodQuality
			Type: System.Single
			Default Value: -1