Type: ProjectM.Scripting.ServerGameManager:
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

	Field: CommandBuffer
		Type: EntityCommandBufferSafe
		Offset in Defining Type: 0x130
		Has Default: False

	Field: DestroyCommandBuffer
		Type: EntityCommandBufferSafe
		Offset in Defining Type: 0x140
		Has Default: False

	Field: SCTTypes
		Type: ProjectM.SCTTypeCollection
		Offset in Defining Type: 0x150
		Has Default: False

	Field: PrefabLookupMap
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity>
		Offset in Defining Type: 0x1C0
		Has Default: False

	Field: ItemGroupHashLookupMap
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemDataDropGroup>
		Offset in Defining Type: 0x1D0
		Has Default: False

	Field: SpatialLookup
		Type: ProjectM.CollisionDetection
		Offset in Defining Type: 0x1E0
		Has Default: False

	Field: _ModificationIDs
		Type: ProjectM.ModificationIDs
		Offset in Defining Type: 0x1F0
		Has Default: False

	Field: _EntityManager
		Type: Unity.Entities.EntityManager
		Offset in Defining Type: 0x200
		Has Default: False

	Field: _TeamChecker
		Type: ProjectM.TeamCheckerMain
		Offset in Defining Type: 0x208
		Has Default: False

	Field: <ItemLookupMap>k__BackingField
		Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData>
		Offset in Defining Type: 0x228
		Has Default: False

	Field: _NetworkedSequence
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x238
		Has Default: False

	Field: _SCTPrefab
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x240
		Has Default: False

	Field: _TriggerData
		Type: Unity.Collections.NativeList`1<ProjectM.Scripting.TriggerData>
		Offset in Defining Type: 0x248
		Has Default: False

	Field: ConditionChecker
		Type: ProjectM.GameplayConditionChecker
		Offset in Defining Type: 0x258
		Has Default: False

	Field: ModificationSourceMappings
		Type: Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity>
		Offset in Defining Type: 0xB00
		Has Default: False

	Field: DeltaTime
		Type: System.Single
		Offset in Defining Type: 0xB10
		Has Default: False

	Field: TimeSinceStartup
		Type: System.Double
		Offset in Defining Type: 0xB18
		Has Default: False

	Field: ServerTime
		Type: System.Double
		Offset in Defining Type: 0xB20
		Has Default: False

	Field: CurveCollection
		Type: ProjectM.CurveCollection
		Offset in Defining Type: 0xB28
		Has Default: False

	Field: Random
		Type: Unity.Mathematics.Random
		Offset in Defining Type: 0xB38
		Has Default: False

	Field: HasDayNightCycle
		Type: System.Boolean
		Offset in Defining Type: 0xB3C
		Has Default: False

	Field: DayNightCycle
		Type: ProjectM.DayNightCycle
		Offset in Defining Type: 0xB40
		Has Default: False

	Method: get_ModificationIDs:
		Accessibility: Public
		Return Type: ProjectM.ModificationIDs
		File Offset 0x02EE9BC0
		Ram Offset 0x182eeadc0
		Virtual Method Slot: 65535

	Method: get_ItemLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
		File Offset 0x02EE9BB0
		Ram Offset 0x182eeadb0
		Virtual Method Slot: 65535

	Method: set_ItemLookupMap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02EE9BE0
		Ram Offset 0x182eeade0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
	Method: get_TriggerData:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<ProjectM.Scripting.TriggerData>
		File Offset 0x02EE9BD0
		Ram Offset 0x182eeadd0
		Virtual Method Slot: 65535

	Method: SetEntityManager:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE9280
		Ram Offset 0x182eea480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: SetConditionChecker:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE9260
		Ram Offset 0x182eea460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: conditionChecker
			Type: ProjectM.GameplayConditionChecker
			Default Value: 
	Method: SetTeamChecker:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE93C0
		Ram Offset 0x182eea5c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: ProjectM.TeamCheckerMain
			Default Value: 
	Method: GetEntityManager:
		Accessibility: Public
		Return Type: Unity.Entities.EntityManager
		File Offset 0x00D48CE0
		Ram Offset 0x180d49ee0
		Virtual Method Slot: 65535

	Method: GetTeamChecker:
		Accessibility: Public
		Return Type: ProjectM.TeamCheckerMain
		File Offset 0x02EE6C60
		Ram Offset 0x182ee7e60
		Virtual Method Slot: 65535

	Method: SetPrefabLookupMap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE92C0
		Ram Offset 0x182eea4c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 1:
			Name: networkedEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SetupModifications:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE93F0
		Ram Offset 0x182eea5f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modificationIds
			Type: ProjectM.ModificationIDs
			Default Value: 
		Parameter 1:
			Name: modificationSourceMappings
			Type: Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity, Unity.Entities.Entity>
			Default Value: 
	Method: SetTriggerData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE93E0
		Ram Offset 0x182eea5e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: triggerData
			Type: Unity.Collections.NativeList`1<ProjectM.Scripting.TriggerData>
			Default Value: 
	Method: SetItemLookupMap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE9290
		Ram Offset 0x182eea490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
	Method: PlaySequenceOnTarget:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE7B10
		Ram Offset 0x182ee8d10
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
			Name: scale
			Type: System.Single
			Default Value: 1
		Parameter 3:
			Name: secondaryTarget
			Type: Unity.Entities.Entity
			Default Value: 
	Method: PlaySequenceOnPosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE7920
		Ram Offset 0x182ee8b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: rotation
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 2:
			Name: sequenceGuid
			Type: ProjectM.SequenceGUID
			Default Value: 
		Parameter 3:
			Name: scale
			Type: System.Single
			Default Value: 1
		Parameter 4:
			Name: secondaryTarget
			Type: Unity.Entities.Entity
			Default Value: 
	Method: PlayImpactSequence:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE7260
		Ram Offset 0x182ee8460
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
			Name: scale
			Type: System.Single
			Default Value: 1
		Parameter 6:
			Name: skipMaterialSequence
			Type: System.Boolean
			Default Value: False
	Method: AddStatChangeListener:
		Accessibility: Public
		Return Type: ProjectM.Scripting.ListenerId
		File Offset 0x02EE4280
		Ram Offset 0x182ee5480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: callback
			Type: ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate
			Default Value: 
		Parameter 3:
			Name: outgoing
			Type: System.Boolean
			Default Value: False
	Method: AddGlobalDeathListener:
		Accessibility: Public
		Return Type: ProjectM.Scripting.ListenerId
		File Offset 0x02EE3B90
		Ram Offset 0x182ee4d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: callback
			Type: ProjectM.Scripting.ServerScriptMapper/GlobalDeathDelegate
			Default Value: 
	Method: AddOnKillListener:
		Accessibility: Public
		Return Type: ProjectM.Scripting.ListenerId
		File Offset 0x02EE4030
		Ram Offset 0x182ee5230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: callback
			Type: ProjectM.Scripting.ServerScriptMapper/OnKillDelegate
			Default Value: 
	Method: AddOnDeathListener:
		Accessibility: Public
		Return Type: ProjectM.Scripting.ListenerId
		File Offset 0x02EE3DE0
		Ram Offset 0x182ee4fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: callback
			Type: ProjectM.Scripting.ServerScriptMapper/OnDeathDelegate
			Default Value: 
	Method: AddEventListener:
		Accessibility: Public
		Return Type: ProjectM.Scripting.ListenerId
		File Offset 0x0194A7B0
		Ram Offset 0x18194b9b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: callback
			Type: ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate
			Default Value: 
	Method: RemoveListener:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE7F10
		Ram Offset 0x182ee9110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: listener
			Type: ProjectM.Scripting.ListenerId
			Default Value: 
	Method: CreateEvent:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x0194B350
		Ram Offset 0x18194c550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: T
			Default Value: 
	Method: ScheduleFunction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE8220
		Ram Offset 0x182ee9420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: time
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: callback
			Type: ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate
			Default Value: 
	Method: SendMessage:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02EE8470
		Ram Offset 0x182ee9670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: functionName
			Type: System.String
			Default Value: 
	Method: DealHealing:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE5920
		Ram Offset 0x182ee6b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: healing
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: trueHealing
			Type: System.Boolean
			Default Value: False
		Parameter 4:
			Name: isLeech
			Type: System.Boolean
			Default Value: False
	Method: DealHealing:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE56D0
		Ram Offset 0x182ee68d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: healing
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: sct
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: trueHealing
			Type: System.Boolean
			Default Value: False
		Parameter 5:
			Name: isLeech
			Type: System.Boolean
			Default Value: False
	Method: DealHealing:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE59E0
		Ram Offset 0x182ee6be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: healing
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: sct
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: trueHealing
			Type: System.Boolean
			Default Value: False
		Parameter 5:
			Name: ignoreAmplify
			Type: System.Boolean
			Default Value: False
		Parameter 6:
			Name: isLeech
			Type: System.Boolean
			Default Value: False
	Method: DealHealing:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE5790
		Ram Offset 0x182ee6990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: healing
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: callback
			Type: ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate
			Default Value: 
		Parameter 4:
			Name: trueHealing
			Type: System.Boolean
			Default Value: False
	Method: DealEnergy:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE5630
		Ram Offset 0x182ee6830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: energy
			Type: System.Single
			Default Value: 
	Method: DealDamage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE5460
		Ram Offset 0x182ee6660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: parameters
			Type: ProjectM.DealDamageParameters
			Default Value: 
		Parameter 3:
			Name: modifier
			Type: System.Single
			Default Value: 1
		Parameter 4:
			Name: callback
			Type: ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate
			Default Value: 
	Method: DealDamage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE4FB0
		Ram Offset 0x182ee61b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: damageType
			Type: ProjectM.MainDamageType
			Default Value: 
		Parameter 3:
			Name: mainFactor
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: resourceFactor
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: siegeFactor
			Type: System.Single
			Default Value: 
		Parameter 6:
			Name: resourceModifier
			Type: System.Single
			Default Value: 
		Parameter 7:
			Name: typeModifiers
			Type: ProjectM.EntityTypeModifiers
			Default Value: 
		Parameter 8:
			Name: modifier
			Type: System.Single
			Default Value: 1
		Parameter 9:
			Name: showSct
			Type: System.Boolean
			Default Value: True
		Parameter 10:
			Name: causeDurabilityLoss
			Type: System.Boolean
			Default Value: True
		Parameter 11:
			Name: isDoT
			Type: System.Boolean
			Default Value: False
		Parameter 12:
			Name: callback
			Type: ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate
			Default Value: 
	Method: DealDamage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE5210
		Ram Offset 0x182ee6410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: typeModifier
			Type: ProjectM.EntityTypeModifiers
			Default Value: 
		Parameter 3:
			Name: rawDamage
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: rawDamagePercent
			Type: System.Single
			Default Value: 0
		Parameter 5:
			Name: modifier
			Type: System.Single
			Default Value: 1
		Parameter 6:
			Name: showSct
			Type: System.Boolean
			Default Value: True
		Parameter 7:
			Name: causeDurabilityLoss
			Type: System.Boolean
			Default Value: True
		Parameter 8:
			Name: isDoT
			Type: System.Boolean
			Default Value: False
		Parameter 9:
			Name: callback
			Type: ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate
			Default Value: 
		Parameter 10:
			Name: mainDamageTye
			Type: ProjectM.MainDamageType
			Default Value: 0
	Method: VerifyComponent:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0194DC60
		Ram Offset 0x18194ee60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: CreateGameplayEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE4950
		Ram Offset 0x182ee5b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: ProjectM.GameplayEventId
			Default Value: 
		Parameter 1:
			Name: spellSource
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: entityOwner
			Type: ProjectM.EntityOwner
			Default Value: 
		Parameter 3:
			Name: spellTarget
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 5:
			Name: originPos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 6:
			Name: pos
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 7:
			Name: rotation
			Type: Unity.Mathematics.quaternion
			Default Value: 
	Method: CreateGameplayEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE46C0
		Ram Offset 0x182ee58c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: ProjectM.GameplayEventId
			Default Value: 
		Parameter 1:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
	Method: CreateGameplayEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE46E0
		Ram Offset 0x182ee58e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: ProjectM.GameplayEventId
			Default Value: 
		Parameter 1:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetInventoryItemCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02EE6B30
		Ram Offset 0x182ee7d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: HasFullInventory:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EE6C90
		Ram Offset 0x182ee7e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryAddInventoryItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EE9490
		Ram Offset 0x182eea690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: stacks
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: remainingStacks
			Type: System.Int32
			Default Value: 
	Method: TryAddInventoryItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EE9410
		Ram Offset 0x182eea610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: stacks
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: remainingStacks
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: startIndex
			Type: System.Nullable`1<System.Int32>
			Default Value: 
		Parameter 5:
			Name: onlyFillEmptySlots
			Type: System.Boolean
			Default Value: 
	Method: TryRemoveInventoryItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EE9B90
		Ram Offset 0x182eead90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: stacks
			Type: System.Int32
			Default Value: 
	Method: TryDropInventoryItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EE9500
		Ram Offset 0x182eea700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: stacks
			Type: System.Int32
			Default Value: 
	Method: TryDropRandomInventoryItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EE9550
		Ram Offset 0x182eea750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: stacks
			Type: System.Int32
			Default Value: 
	Method: TryDropRandomInventoryItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EE9610
		Ram Offset 0x182eea810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: CreateDroppedItemEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE4670
		Ram Offset 0x182ee5870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: stacks
			Type: System.Int32
			Default Value: 
	Method: CreateStacksIncreaseEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE4F70
		Ram Offset 0x182ee6170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buff
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: oldStacks
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: newStacks
			Type: System.Int32
			Default Value: 
	Method: CreateDroppedItemEntity:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE4610
		Ram Offset 0x182ee5810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: itemType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: stacks
			Type: System.Int32
			Default Value: 
	Method: InstantiateBuffEntityImmediate:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02EE6D60
		Ram Offset 0x182ee7f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: creator
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: callback
			Type: ProjectM.Scripting.ServerScriptMapper/OnSpawnedDelegate
			Default Value: 
	Method: TryInstantiateBuffEntityImmediate:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EE9660
		Ram Offset 0x182eea860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: creator
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: callback
			Type: ProjectM.Scripting.ServerScriptMapper/OnSpawnedDelegate
			Default Value: 
	Method: TryInstantiateBuffEntityImmediate:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EE9690
		Ram Offset 0x182eea890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: creator
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 3:
			Name: buffEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: callback
			Type: ProjectM.Scripting.ServerScriptMapper/OnSpawnedDelegate
			Default Value: 
	Method: CreateKnockback:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE4A00
		Ram Offset 0x182ee5c00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: creator
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: direction
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: duration
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: range
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: knockbackPower
			Type: ProjectM.KnockbackPower
			Default Value: 
	Method: AddComponentData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0194A5D0
		Ram Offset 0x18194b7d0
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
		File Offset 0x0194C920
		Ram Offset 0x18194db20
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
	Method: TryGetBuffer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0194CC50
		Ram Offset 0x18194de50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: output
			Type: Unity.Entities.DynamicBuffer`1<T>
			Default Value: 
	Method: GetBuffer:
		Accessibility: Public
		Return Type: Unity.Entities.DynamicBuffer`1<T>
		File Offset 0x0194B930
		Ram Offset 0x18194cb30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryAddToBuffer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0194D770
		Ram Offset 0x18194e970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: element
			Type: T
			Default Value: 
	Method: TryAddToBufferUnique:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0194D680
		Ram Offset 0x18194e880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: element
			Type: T
			Default Value: 
	Method: GetComponent:
		Accessibility: Public
		Return Type: T
		File Offset 0x0194B970
		Ram Offset 0x18194cb70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetComponents:
		Accessibility: Public
		Return Type: System.ValueTuple`2<T1, T2>
		File Offset 0x0194C5B0
		Ram Offset 0x18194d7b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetComponents:
		Accessibility: Public
		Return Type: System.ValueTuple`3<T1, T2, T3>
		File Offset 0x0194C540
		Ram Offset 0x18194d740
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
		File Offset 0x0194BA10
		Ram Offset 0x18194cc10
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
		File Offset 0x0194CB60
		Ram Offset 0x18194dd60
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
		File Offset 0x0194C9E0
		Ram Offset 0x18194dbe0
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
		File Offset 0x0194CC50
		Ram Offset 0x18194de50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: component
			Type: T
			Default Value: 
	Method: TryGetRequiredComponent:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0194D840
		Ram Offset 0x18194ea40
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
		File Offset 0x0194D820
		Ram Offset 0x18194ea20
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
		File Offset 0x0194C730
		Ram Offset 0x18194d930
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
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

	Method: TryGetSingletonEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0194BA10
		Ram Offset 0x18194cc10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasBuff:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0194BA10
		Ram Offset 0x18194cc10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasBuff:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EE6C80
		Ram Offset 0x182ee7e80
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
		File Offset 0x02EE9630
		Ram Offset 0x182eea830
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
		File Offset 0x02EE5AD0
		Ram Offset 0x182ee6cd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: DestroyImmediate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE5AB0
		Ram Offset 0x182ee6cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetDebugName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02EE6A70
		Ram Offset 0x182ee7c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: InstantiateEntityImmediate:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02EE6E30
		Ram Offset 0x182ee8030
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
		File Offset 0x02EE6E70
		Ram Offset 0x182ee8070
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
		File Offset 0x02EE6DA0
		Ram Offset 0x182ee7fa0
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
		File Offset 0x02EE6DF0
		Ram Offset 0x182ee7ff0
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
		File Offset 0x02EE6C30
		Ram Offset 0x182ee7e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: GetOwnerOrSelf:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x02EE6BE0
		Ram Offset 0x182ee7de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetOwner:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x02EE6C20
		Ram Offset 0x182ee7e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasOwner:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EE6D50
		Ram Offset 0x182ee7f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetOwner:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EE9650
		Ram Offset 0x182eea850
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
		File Offset 0x02EE6A80
		Ram Offset 0x182ee7c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetBloodMoonBuffBonus:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02EE6A10
		Ram Offset 0x182ee7c10
		Virtual Method Slot: 65535

	Method: InterruptCast:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE6E80
		Ram Offset 0x182ee8080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetAbilityCooldown:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02EE6020
		Ram Offset 0x182ee7220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: abilityType
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: GetAbilityGroupCooldown:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02EE67E0
		Ram Offset 0x182ee79e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: abilityGroupType
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: GetAbilityGroupCooldown:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02EE6970
		Ram Offset 0x182ee7b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: abilityGroupSlot
			Type: System.Int32
			Default Value: 
	Method: GetAbilityGroupCooldown_Internal:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x02EE6600
		Ram Offset 0x182ee7800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: abilitySlots
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>
			Default Value: 
		Parameter 1:
			Name: abilityGroupIndex
			Type: System.Int32
			Default Value: 
	Method: SetAbilityCooldown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE8780
		Ram Offset 0x182ee9980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: abilityType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: cooldown
			Type: System.Single
			Default Value: 
	Method: SetAbilityGroupCooldown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE90C0
		Ram Offset 0x182eea2c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: abilityGroupType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: cooldown
			Type: System.Single
			Default Value: 
	Method: SetAbilityGroupCooldown:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE9020
		Ram Offset 0x182eea220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: abilityGroupSlot
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: cooldown
			Type: System.Single
			Default Value: 
	Method: SetAbilityGroupCooldown_Internal:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02EE8DF0
		Ram Offset 0x182ee9ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: abilitySlots
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>
			Default Value: 
		Parameter 1:
			Name: abilityGroupIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: cooldown
			Type: System.Single
			Default Value: 
	Method: GetAbilityCharges:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02EE5DE0
		Ram Offset 0x182ee6fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: abilityType
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: GetAbilityGroupCharges:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02EE63D0
		Ram Offset 0x182ee75d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: abilityGroupType
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: GetAbilityGroupCharges:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02EE6560
		Ram Offset 0x182ee7760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: abilityGroupSlot
			Type: System.Int32
			Default Value: 
	Method: GetAbilityGroupCharges_Internal:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x02EE62B0
		Ram Offset 0x182ee74b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: abilitySlots
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>
			Default Value: 
		Parameter 1:
			Name: abilityGroupIndex
			Type: System.Int32
			Default Value: 
	Method: SetAbilityCharges:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE8520
		Ram Offset 0x182ee9720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: abilityType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: charges
			Type: System.Int32
			Default Value: 
	Method: SetAbilityGroupCharges:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE8C50
		Ram Offset 0x182ee9e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: abilityGroupType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: charges
			Type: System.Int32
			Default Value: 
	Method: SetAbilityGroupCharges:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE8BB0
		Ram Offset 0x182ee9db0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: abilityGroupSlot
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: charges
			Type: System.Int32
			Default Value: 
	Method: SetAbilityGroupCharges_Internal:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02EE8A60
		Ram Offset 0x182ee9c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: abilitySlots
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.AbilityGroupSlotBuffer>
			Default Value: 
		Parameter 1:
			Name: abilityGroupIndex
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: charges
			Type: System.Int32
			Default Value: 
	Method: ForceCastAbilityGroup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE5B00
		Ram Offset 0x182ee6d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: abilityGroupSlot
			Type: System.Int32
			Default Value: 
	Method: ForceCastAbilityGroup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE5C50
		Ram Offset 0x182ee6e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: forceCastAbility
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: ModifyAbilityGroupOnSlot:
		Accessibility: Public
		Return Type: ProjectM.ModificationId
		File Offset 0x02EE7050
		Ram Offset 0x182ee8250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: abilitySlot
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: newAbilityGroup
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: priority
			Type: System.Int32
			Default Value: 0
	Method: RemoveAbilityGroupModificationOnSlot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE7D50
		Ram Offset 0x182ee8f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: abilitySlot
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: modificationId
			Type: ProjectM.ModificationId
			Default Value: 
	Method: IsAllies:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EE6F90
		Ram Offset 0x182ee8190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: ProjectM.Team
			Default Value: 
		Parameter 1:
			Name: targetTeam
			Type: ProjectM.Team
			Default Value: 
	Method: IsEnemies:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EE6FF0
		Ram Offset 0x182ee81f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: team
			Type: ProjectM.Team
			Default Value: 
		Parameter 1:
			Name: targetTeam
			Type: ProjectM.Team
			Default Value: 
	Method: ApplyModification:
		Accessibility: Public
		Return Type: Modifiable
		File Offset 0x0194AFF0
		Ram Offset 0x18194c1f0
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
		File Offset 0x0194C7D0
		Ram Offset 0x18194d9d0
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
		File Offset 0x0194C940
		Ram Offset 0x18194db40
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
	Method: CreateScrollingCombatText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE4D60
		Ram Offset 0x182ee5f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: sctType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: source
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 5:
			Name: sourceItemType
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: CreateScrollingCombatText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE4EB0
		Ram Offset 0x182ee60b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: ProjectM.AssetGuid
			Default Value: 
		Parameter 1:
			Name: sctType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: color
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 5:
			Name: value
			Type: System.Single
			Default Value: 0
	Method: CreateScrollingCombatText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EE4DF0
		Ram Offset 0x182ee5ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: ProjectM.AssetGuid
			Default Value: 
		Parameter 1:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 2:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: color
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 4:
			Name: value
			Type: System.Single
			Default Value: 0
	Method: CheckCondition:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02EE4500
		Ram Offset 0x182ee5700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: self
			Type: ProjectM.Scripting.SelfServer
			Default Value: 
		Parameter 1:
			Name: owner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: conditionId
			Type: System.Int32
			Default Value: 
	Method: AppendToBufferDeferred:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0194AF60
		Ram Offset 0x18194c160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: element
			Type: T
			Default Value: 