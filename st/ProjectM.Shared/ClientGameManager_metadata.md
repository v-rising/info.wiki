Type: ProjectM.Scripting.ClientGameManager:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: DependenciesInitialized
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: PhysicsData
		Type: ProjectM.Scripting.PhysicsData
		Offset in Defining Type: 0x8
		Has Default: False

	Field: _ModificationIDs
		Type: ProjectM.ModificationIDs
		Offset in Defining Type: 0x130
		Has Default: False

	Field: ModificationSourceMappings
		Type: Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity>
		Offset in Defining Type: 0x140
		Has Default: False

	Field: _EntityManager
		Type: Unity.Entities.EntityManager
		Offset in Defining Type: 0x150
		Has Default: False

	Field: _TeamChecker
		Type: ProjectM.TeamCheckerMain
		Offset in Defining Type: 0x158
		Has Default: False

	Field: DestroyCommandBuffer
		Type: EntityCommandBufferSafe
		Offset in Defining Type: 0x178
		Has Default: False

	Field: CommandBuffer
		Type: EntityCommandBufferSafe
		Offset in Defining Type: 0x188
		Has Default: False

	Field: _PrefabLookupMap
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity>
		Offset in Defining Type: 0x198
		Has Default: False

	Field: CurveCollection
		Type: ProjectM.CurveCollection
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: <SCTPrefab>k__BackingField
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x1B8
		Has Default: False

	Field: DeltaTime
		Type: System.Single
		Offset in Defining Type: 0x1C0
		Has Default: False

	Field: Time
		Type: System.Double
		Offset in Defining Type: 0x1C8
		Has Default: False

	Field: ConditionChecker
		Type: ProjectM.GameplayConditionChecker
		Offset in Defining Type: 0x1D0
		Has Default: False

	Method: get_ModificationIDs:
		Accessibility: Public
		Return Type: ProjectM.ModificationIDs
		File Offset 0x013C0410
		Ram Offset 0x1813c1010
		Virtual Method Slot: 65535

	Method: get_SCTPrefab:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x013C0420
		Ram Offset 0x1813c1020
		Virtual Method Slot: 65535

	Method: set_SCTPrefab:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x013C0430
		Ram Offset 0x1813c1030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SetEntityManager:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013C0270
		Ram Offset 0x1813c0e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: SetTeamChecker:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013C02C0
		Ram Offset 0x1813c0ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: ProjectM.TeamCheckerMain
			Default Value: 
	Method: SetConditionChecker:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013C0250
		Ram Offset 0x1813c0e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: conditionChecker
			Type: ProjectM.GameplayConditionChecker
			Default Value: 
	Method: SetupModifications:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013C02E0
		Ram Offset 0x1813c0ee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modificationIds
			Type: ProjectM.ModificationIDs
			Default Value: 
		Parameter 1:
			Name: modificationSourceMappings
			Type: Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity, Unity.Entities.Entity>
			Default Value: 
	Method: SetPrefabLookupMap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013C0280
		Ram Offset 0x1813c0e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
	Method: SpawnEntity:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x013C0300
		Ram Offset 0x1813c0f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: PlaySequenceOneShot:
		Accessibility: Public
		Return Type: ProjectM.SequenceState
		File Offset 0x013BFCB0
		Ram Offset 0x1813c08b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: sequenceGuid
			Type: ProjectM.SequenceGUID
			Default Value: 
		Parameter 2:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
	Method: PlaySequenceOneShot:
		Accessibility: Public
		Return Type: ProjectM.SequenceState
		File Offset 0x013BFB50
		Ram Offset 0x1813c0750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: sequenceGuid
			Type: ProjectM.SequenceGUID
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
		Return Type: System.Void
		File Offset 0x013C0150
		Ram Offset 0x1813c0d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: sequenceState
			Type: ProjectM.SequenceState
			Default Value: 
		Parameter 2:
			Name: sequenceGuid
			Type: ProjectM.SequenceGUID
			Default Value: 
		Parameter 3:
			Name: source
			Type: Unity.Entities.Entity
			Default Value: 
	Method: PlaySequence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013BFD70
		Ram Offset 0x1813c0970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: sequenceState
			Type: ProjectM.SequenceState
			Default Value: 
		Parameter 2:
			Name: sequenceGuid
			Type: ProjectM.SequenceGUID
			Default Value: 
		Parameter 3:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: source
			Type: Unity.Entities.Entity
			Default Value: 
	Method: PlaySequence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013BFE50
		Ram Offset 0x1813c0a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: sequenceState
			Type: ProjectM.SequenceState
			Default Value: 
		Parameter 2:
			Name: sequenceGuid
			Type: ProjectM.SequenceGUID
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
			Name: source
			Type: Unity.Entities.Entity
			Default Value: 
	Method: PlayImpactSequence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013BFAC0
		Ram Offset 0x1813c06c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: impactMappingGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: target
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
		Parameter 4:
			Name: impactSequenceGuid
			Type: ProjectM.SequenceGUID
			Default Value: 
		Parameter 5:
			Name: skipMaterialSequence
			Type: System.Boolean
			Default Value: False
	Method: GetEntityManager:
		Accessibility: Public
		Return Type: Unity.Entities.EntityManager
		File Offset 0x0126E9A0
		Ram Offset 0x18126f5a0
		Virtual Method Slot: 65535

	Method: GetTeamChecker:
		Accessibility: Public
		Return Type: ProjectM.TeamCheckerMain
		File Offset 0x013BF9A0
		Ram Offset 0x1813c05a0
		Virtual Method Slot: 65535

	Method: Exists:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x013BF850
		Ram Offset 0x1813c0450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetList:
		Accessibility: Public
		Return Type: ProjectM.Scripting.DataList`1<T>
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetBuffer:
		Accessibility: Public
		Return Type: Unity.Entities.DynamicBuffer`1<T>
		File Offset 0x0035E090
		Ram Offset 0x18035ec90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetComponent:
		Accessibility: Public
		Return Type: T
		File Offset 0x0035E0D0
		Ram Offset 0x18035ecd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetComponents:
		Accessibility: Public
		Return Type: System.ValueTuple`2<T1, T2>
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetComponents:
		Accessibility: Public
		Return Type: System.ValueTuple`3<T1, T2, T3>
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetComponents:
		Accessibility: Public
		Return Type: System.ValueTuple`4<T1, T2, T3, T4>
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasComponent:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0035E0D0
		Ram Offset 0x18035ecd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasComponents:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasComponents:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasComponents:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SetComponentImmediate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0035E660
		Ram Offset 0x18035f260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: component
			Type: T
			Default Value: 
	Method: SetComponentDeferred:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0035E620
		Ram Offset 0x18035f220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: component
			Type: T
			Default Value: 
	Method: TryGetComponent:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0035E9D0
		Ram Offset 0x18035f5d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: component
			Type: T
			Default Value: 
	Method: TryGetComponents:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0035EAE0
		Ram Offset 0x18035f6e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: component1
			Type: T1
			Default Value: 
		Parameter 2:
			Name: component2
			Type: T2
			Default Value: 
	Method: TryGetComponents:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: component1
			Type: T1
			Default Value: 
		Parameter 2:
			Name: component2
			Type: T2
			Default Value: 
		Parameter 3:
			Name: component3
			Type: T3
			Default Value: 
	Method: TryGetComponents:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: component1
			Type: T1
			Default Value: 
		Parameter 2:
			Name: component2
			Type: T2
			Default Value: 
		Parameter 3:
			Name: component3
			Type: T3
			Default Value: 
		Parameter 4:
			Name: component4
			Type: T4
			Default Value: 
	Method: HasSingleton:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

	Method: GetSingleton:
		Accessibility: Public
		Return Type: T
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

	Method: TryGetSingleton:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: component
			Type: T
			Default Value: 
	Method: GetSingletonEntity:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x0035E5C0
		Ram Offset 0x18035f1c0
		Virtual Method Slot: 65535

	Method: GetLocalCharacter:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x013BF920
		Ram Offset 0x1813c0520
		Virtual Method Slot: 65535

	Method: TryGetSingletonEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: AddComponentData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0035DF00
		Ram Offset 0x18035eb00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: componentData
			Type: T
			Default Value: 
	Method: RemoveComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetBuffer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0035E9D0
		Ram Offset 0x18035f5d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: output
			Type: Unity.Entities.DynamicBuffer`1<T>
			Default Value: 
	Method: HasBuff:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasBuff:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x013BF9C0
		Ram Offset 0x1813c05c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: buffPrefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: TryGetBuff:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x013C03E0
		Ram Offset 0x1813c0fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: entityGUID
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: buff
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetBuff:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: buff
			Type: Unity.Entities.Entity
			Default Value: 
	Method: Destroy:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x013BF820
		Ram Offset 0x1813c0420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetDebugName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x013BF860
		Ram Offset 0x1813c0460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: InstantiateEntityImmediate:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x013BFA70
		Ram Offset 0x1813c0670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: owner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: InstantiateEntityImmediate:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x013BFAB0
		Ram Offset 0x1813c06b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: owner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefab
			Type: Unity.Entities.Entity
			Default Value: 
	Method: InstantiateEntityDeferred:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x013BFA20
		Ram Offset 0x1813c0620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: owner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: InstantiateEntityDeferred:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x013BF9E0
		Ram Offset 0x1813c05e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: owner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefab
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetPrefabEntity:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x013BF970
		Ram Offset 0x1813c0570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: GetOwner:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x013BF960
		Ram Offset 0x1813c0560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasOwner:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x013BF9D0
		Ram Offset 0x1813c05d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetOwner:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x013C0400
		Ram Offset 0x1813c1000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: result
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetInput:
		Accessibility: Public
		Return Type: ProjectM.EntityInput
		File Offset 0x013BF870
		Ram Offset 0x1813c0470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: ApplyModification:
		Accessibility: Public
		Return Type: Modifiable
		File Offset 0x0035DF40
		Ram Offset 0x18035eb40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modifiable
			Type: Modifiable
			Default Value: 
		Parameter 1:
			Name: modificationId
			Type: ProjectM.ModificationId
			Default Value: 
		Parameter 2:
			Name: applier
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: modType
			Type: ProjectM.ModificationType
			Default Value: 
		Parameter 5:
			Name: modValue
			Type: ValueType
			Default Value: 
		Parameter 6:
			Name: priority
			Type: System.Int32
			Default Value: 0
	Method: ModifyModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modifiable
			Type: Modifiable
			Default Value: 
		Parameter 1:
			Name: modificationId
			Type: ProjectM.ModificationId
			Default Value: 
		Parameter 2:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: modValue
			Type: ValueType
			Default Value: 
	Method: RemoveModification:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0035E5E0
		Ram Offset 0x18035f1e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modifiable
			Type: Modifiable
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: modificationId
			Type: ProjectM.ModificationId
			Default Value: 