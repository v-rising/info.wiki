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
		File Offset 0x01540BD0
		Ram Offset 0x1815417d0
		Virtual Method Slot: 65535

	Method: get_ItemLookupMap:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
		File Offset 0x01540BC0
		Ram Offset 0x1815417c0
		Virtual Method Slot: 65535

	Method: set_ItemLookupMap:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01540BF0
		Ram Offset 0x1815417f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, ProjectM.ItemData>
			Default Value: 
	Method: get_TriggerData:
		Accessibility: Public
		Return Type: Unity.Collections.NativeList`1<ProjectM.Scripting.TriggerData>
		File Offset 0x01540BE0
		Ram Offset 0x1815417e0
		Virtual Method Slot: 65535

	Method: SetEntityManager:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01540290
		Ram Offset 0x181540e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: SetConditionChecker:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01540270
		Ram Offset 0x181540e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: conditionChecker
			Type: ProjectM.GameplayConditionChecker
			Default Value: 
	Method: SetTeamChecker:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015403D0
		Ram Offset 0x181540fd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: ProjectM.TeamCheckerMain
			Default Value: 
	Method: GetEntityManager:
		Accessibility: Public
		Return Type: Unity.Entities.EntityManager
		File Offset 0x00E0DF10
		Ram Offset 0x180e0eb10
		Virtual Method Slot: 65535

	Method: GetTeamChecker:
		Accessibility: Public
		Return Type: ProjectM.TeamCheckerMain
		File Offset 0x0153DC70
		Ram Offset 0x18153e870
		Virtual Method Slot: 65535

	Method: SetPrefabLookupMap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015402D0
		Ram Offset 0x181540ed0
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
		File Offset 0x01540400
		Ram Offset 0x181541000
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
		File Offset 0x015403F0
		Ram Offset 0x181540ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: triggerData
			Type: Unity.Collections.NativeList`1<ProjectM.Scripting.TriggerData>
			Default Value: 
	Method: SetItemLookupMap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x015402A0
		Ram Offset 0x181540ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
	Method: PlaySequenceOnTarget:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0153EB20
		Ram Offset 0x18153f720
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
		File Offset 0x0153E930
		Ram Offset 0x18153f530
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
		File Offset 0x0153E270
		Ram Offset 0x18153ee70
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
		File Offset 0x0153B290
		Ram Offset 0x18153be90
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
		File Offset 0x0153ABA0
		Ram Offset 0x18153b7a0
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
		File Offset 0x0153B040
		Ram Offset 0x18153bc40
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
		File Offset 0x0153ADF0
		Ram Offset 0x18153b9f0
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
		File Offset 0x005686E0
		Ram Offset 0x1805692e0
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
		File Offset 0x0153EF20
		Ram Offset 0x18153fb20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: listener
			Type: ProjectM.Scripting.ListenerId
			Default Value: 
	Method: CreateEvent:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x00569280
		Ram Offset 0x180569e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: T
			Default Value: 
	Method: ScheduleFunction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0153F230
		Ram Offset 0x18153fe30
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
		File Offset 0x0153F480
		Ram Offset 0x181540080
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
		File Offset 0x0153C930
		Ram Offset 0x18153d530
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
		File Offset 0x0153C6E0
		Ram Offset 0x18153d2e0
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
		File Offset 0x0153C9F0
		Ram Offset 0x18153d5f0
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
		File Offset 0x0153C7A0
		Ram Offset 0x18153d3a0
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
		File Offset 0x0153C640
		Ram Offset 0x18153d240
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
		File Offset 0x0153C470
		Ram Offset 0x18153d070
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
		File Offset 0x0153BFC0
		Ram Offset 0x18153cbc0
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
		File Offset 0x0153C220
		Ram Offset 0x18153ce20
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
		File Offset 0x02008A50
		Ram Offset 0x182009650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: CreateGameplayEvent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0153B960
		Ram Offset 0x18153c560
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
		File Offset 0x0153B6D0
		Ram Offset 0x18153c2d0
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
		File Offset 0x0153B6F0
		Ram Offset 0x18153c2f0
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
		File Offset 0x0153DB40
		Ram Offset 0x18153e740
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
		File Offset 0x0153DCA0
		Ram Offset 0x18153e8a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: target
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryAddInventoryItem:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x015404A0
		Ram Offset 0x1815410a0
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
		File Offset 0x01540420
		Ram Offset 0x181541020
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
		File Offset 0x01540BA0
		Ram Offset 0x1815417a0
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
		File Offset 0x01540510
		Ram Offset 0x181541110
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
		File Offset 0x01540560
		Ram Offset 0x181541160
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
		File Offset 0x01540620
		Ram Offset 0x181541220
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
		File Offset 0x0153B680
		Ram Offset 0x18153c280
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
		File Offset 0x0153BF80
		Ram Offset 0x18153cb80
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
		File Offset 0x0153B620
		Ram Offset 0x18153c220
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
		File Offset 0x0153DD70
		Ram Offset 0x18153e970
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
		File Offset 0x01540670
		Ram Offset 0x181541270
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
		File Offset 0x015406A0
		Ram Offset 0x1815412a0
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
		File Offset 0x0153BA10
		Ram Offset 0x18153c610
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
		File Offset 0x00568500
		Ram Offset 0x180569100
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
		File Offset 0x0056A850
		Ram Offset 0x18056b450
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
		File Offset 0x0056AB80
		Ram Offset 0x18056b780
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
		File Offset 0x00569860
		Ram Offset 0x18056a460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryAddToBuffer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0056B6A0
		Ram Offset 0x18056c2a0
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
		File Offset 0x0056B5B0
		Ram Offset 0x18056c1b0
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
		File Offset 0x005698A0
		Ram Offset 0x18056a4a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetComponents:
		Accessibility: Public
		Return Type: System.ValueTuple`2<T1, T2>
		File Offset 0x0056A4E0
		Ram Offset 0x18056b0e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetComponents:
		Accessibility: Public
		Return Type: System.ValueTuple`3<T1, T2, T3>
		File Offset 0x0056A470
		Ram Offset 0x18056b070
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
		File Offset 0x00569940
		Ram Offset 0x18056a540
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
		File Offset 0x0056AA90
		Ram Offset 0x18056b690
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
		File Offset 0x0056A910
		Ram Offset 0x18056b510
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
		File Offset 0x0056AB80
		Ram Offset 0x18056b780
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
		File Offset 0x02008630
		Ram Offset 0x182009230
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
		File Offset 0x02008610
		Ram Offset 0x182009210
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
		File Offset 0x0056A660
		Ram Offset 0x18056b260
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
		File Offset 0x00569940
		Ram Offset 0x18056a540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasBuff:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00569940
		Ram Offset 0x18056a540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasBuff:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0153DC90
		Ram Offset 0x18153e890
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
		File Offset 0x01540640
		Ram Offset 0x181541240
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
		File Offset 0x0153CAE0
		Ram Offset 0x18153d6e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: DestroyImmediate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0153CAC0
		Ram Offset 0x18153d6c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetDebugName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0153DA80
		Ram Offset 0x18153e680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: InstantiateEntityImmediate:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x0153DE40
		Ram Offset 0x18153ea40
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
		File Offset 0x0153DE80
		Ram Offset 0x18153ea80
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
		File Offset 0x0153DDB0
		Ram Offset 0x18153e9b0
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
		File Offset 0x0153DE00
		Ram Offset 0x18153ea00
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
		File Offset 0x0153DC40
		Ram Offset 0x18153e840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: GetOwnerOrSelf:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x0153DBF0
		Ram Offset 0x18153e7f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetOwner:
		Accessibility: Public
		Return Type: Unity.Entities.Entity
		File Offset 0x0153DC30
		Ram Offset 0x18153e830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasOwner:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0153DD60
		Ram Offset 0x18153e960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetOwner:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01540660
		Ram Offset 0x181541260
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
		File Offset 0x0153DA90
		Ram Offset 0x18153e690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetBloodMoonBuffBonus:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0153DA20
		Ram Offset 0x18153e620
		Virtual Method Slot: 65535

	Method: InterruptCast:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0153DE90
		Ram Offset 0x18153ea90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: character
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetAbilityCooldown:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x0153D030
		Ram Offset 0x18153dc30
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
		File Offset 0x0153D7F0
		Ram Offset 0x18153e3f0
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
		File Offset 0x0153D980
		Ram Offset 0x18153e580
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
		File Offset 0x0153D610
		Ram Offset 0x18153e210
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
		File Offset 0x0153F790
		Ram Offset 0x181540390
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
		File Offset 0x015400D0
		Ram Offset 0x181540cd0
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
		File Offset 0x01540030
		Ram Offset 0x181540c30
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
		File Offset 0x0153FE00
		Ram Offset 0x181540a00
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
		File Offset 0x0153CDF0
		Ram Offset 0x18153d9f0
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
		File Offset 0x0153D3E0
		Ram Offset 0x18153dfe0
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
		File Offset 0x0153D570
		Ram Offset 0x18153e170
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
		File Offset 0x0153D2C0
		Ram Offset 0x18153dec0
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
		File Offset 0x0153F530
		Ram Offset 0x181540130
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
		File Offset 0x0153FC60
		Ram Offset 0x181540860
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
		File Offset 0x0153FBC0
		Ram Offset 0x1815407c0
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
		File Offset 0x0153FA70
		Ram Offset 0x181540670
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
		File Offset 0x0153CB10
		Ram Offset 0x18153d710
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
		File Offset 0x0153CC60
		Ram Offset 0x18153d860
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
		File Offset 0x0153E060
		Ram Offset 0x18153ec60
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
		File Offset 0x0153ED60
		Ram Offset 0x18153f960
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
		File Offset 0x0153DFA0
		Ram Offset 0x18153eba0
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
		File Offset 0x0153E000
		Ram Offset 0x18153ec00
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
		File Offset 0x00568F20
		Ram Offset 0x180569b20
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
		File Offset 0x0056A700
		Ram Offset 0x18056b300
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
		File Offset 0x0056A870
		Ram Offset 0x18056b470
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
		File Offset 0x0153BD70
		Ram Offset 0x18153c970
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
		File Offset 0x0153BEC0
		Ram Offset 0x18153cac0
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
		File Offset 0x0153BE00
		Ram Offset 0x18153ca00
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
		File Offset 0x0153B510
		Ram Offset 0x18153c110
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
		File Offset 0x00568E90
		Ram Offset 0x180569a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: element
			Type: T
			Default Value: 