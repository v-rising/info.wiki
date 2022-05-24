Type: ProjectM.SequenceUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: PlayImpactSequence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EDF6D0
		Ram Offset 0x182ee08d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: impactMappingGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 5:
			Name: rotation
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 6:
			Name: impactSequenceGuid
			Type: ProjectM.SequenceGUID
			Default Value: 
		Parameter 7:
			Name: skipMaterialSequence
			Type: System.Boolean
			Default Value: False
	Method: PlaySequence:
		Accessibility: Public
		Return Type: ProjectM.SequenceState
		File Offset 0x02EDFF70
		Ram Offset 0x182ee1170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: sequencePrefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: rotation
			Type: Unity.Mathematics.quaternion
			Default Value: 
	Method: PlaySequence:
		Accessibility: Public
		Return Type: ProjectM.SequenceState
		File Offset 0x02EDFDB0
		Ram Offset 0x182ee0fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: sequencePrefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: secondaryTargetEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: PlaySequence:
		Accessibility: Public
		Return Type: ProjectM.SequenceState
		File Offset 0x02EDFF10
		Ram Offset 0x182ee1110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: sequencePrefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: translation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 4:
			Name: rotation
			Type: Unity.Transforms.Rotation
			Default Value: 
		Parameter 5:
			Name: secondaryTargetEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: PlaySequence:
		Accessibility: Public
		Return Type: ProjectM.SequenceState
		File Offset 0x02EDFEB0
		Ram Offset 0x182ee10b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: sequencePrefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: translation
			Type: Unity.Transforms.Translation
			Default Value: 
		Parameter 4:
			Name: rotation
			Type: Unity.Transforms.Rotation
			Default Value: 
	Method: PlaySequence:
		Accessibility: Public
		Return Type: ProjectM.SequenceState
		File Offset 0x02EE0490
		Ram Offset 0x182ee1690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: sequencePrefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: rotation
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 5:
			Name: oneShot
			Type: System.Boolean
			Default Value: True
		Parameter 6:
			Name: secondaryTargetEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: PlaySequence:
		Accessibility: Public
		Return Type: ProjectM.SequenceState
		File Offset 0x02EDFB90
		Ram Offset 0x182ee0d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: commandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: sequencePrefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: rotation
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 5:
			Name: oneShot
			Type: System.Boolean
			Default Value: True
		Parameter 6:
			Name: secondaryTargetEntity
			Type: Unity.Entities.Entity
			Default Value: 