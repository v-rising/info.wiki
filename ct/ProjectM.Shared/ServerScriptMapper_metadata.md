Type: ProjectM.Scripting.ServerScriptMapper:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1
		ProjectM.Scripting.ServerScriptMapper/SpawnDelegate
		ProjectM.Scripting.ServerScriptMapper/UpdateDelegate
		ProjectM.Scripting.ServerScriptMapper/DestroyDelegate
		ProjectM.Scripting.ServerScriptMapper/OnTickDelegate
		ProjectM.Scripting.ServerScriptMapper/MessageDelegate
		ProjectM.Scripting.ServerScriptMapper/GameplayEventCallbackDelegate
		ProjectM.Scripting.ServerScriptMapper/AbilityCastStartedCallbackDelegate
		ProjectM.Scripting.ServerScriptMapper/AbilityCastUpdateCallbackDelegate
		ProjectM.Scripting.ServerScriptMapper/AbilityCastFinishedCallbackDelegate
		ProjectM.Scripting.ServerScriptMapper/AbilityCastEndedCallbackDelegate
		ProjectM.Scripting.ServerScriptMapper/AbilityPostCastFinishedCallbackDelegate
		ProjectM.Scripting.ServerScriptMapper/AbilityPostCastEndedCallbackDelegate
		ProjectM.Scripting.ServerScriptMapper/AbilityInterruptCallbackDelegate
		ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate
		ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate
		ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate
		ProjectM.Scripting.ServerScriptMapper/GlobalDeathDelegate
		ProjectM.Scripting.ServerScriptMapper/OnKillDelegate
		ProjectM.Scripting.ServerScriptMapper/OnDeathDelegate
		ProjectM.Scripting.ServerScriptMapper/OnSpawnedDelegate
		ProjectM.Scripting.ServerScriptMapper/OnPlacementResultDelegate
		ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate

	Field: _SpawnFuncs
		Type: ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/SpawnDelegate>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _UpdateFuncs
		Type: ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/UpdateDelegate>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _DestroyFuncs
		Type: ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/DestroyDelegate>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _OnTickFuncs
		Type: ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/OnTickDelegate>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _MessageFuncs
		Type: ProjectM.Scripting.GenericGameFunction`1<ProjectM.Scripting.ServerScriptMapper/MessageDelegate>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _AbilityCastStartedCallbacks
		Type: ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastStartedCallbackDelegate>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _AbilityCastUpdateCallbacks
		Type: ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastUpdateCallbackDelegate>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _AbilityCastFinishedCallbacks
		Type: ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastFinishedCallbackDelegate>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _AbilityCastEndedCallbacks
		Type: ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityCastEndedCallbackDelegate>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _AbilityPostCastFinishedCallbacks
		Type: ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityPostCastFinishedCallbackDelegate>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _AbilityPostCastEndedCallbacks
		Type: ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityPostCastEndedCallbackDelegate>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _AbilityInterruptedCallbacks
		Type: ProjectM.Scripting.GameFunction`1<ProjectM.Scripting.ServerScriptMapper/AbilityInterruptCallbackDelegate>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _GameplayEventCallbackFunctions
		Type: ProjectM.Scripting.GenericGameFunction`1<ProjectM.Scripting.ServerScriptMapper/GameplayEventCallbackDelegate>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _ScheduledFunctions
		Type: ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _StatChangeCallbackFunctions
		Type: ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _TriggerCallbackFunctions
		Type: ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate>
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _GlobalDeathFunctions
		Type: ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/GlobalDeathDelegate>
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _OnKillFunctions
		Type: ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnKillDelegate>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _OnDeathFunctions
		Type: ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnDeathDelegate>
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _OnSpawnedFunctions
		Type: ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnSpawnedDelegate>
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _GenericEventFunctions
		Type: ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate>
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _OnPlacementResultFunctions
		Type: ProjectM.Scripting.ServerScriptMapper/ScriptableFunction`1<ProjectM.Scripting.ServerScriptMapper/OnPlacementResultDelegate>
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _ServerGameManager
		Type: ProjectM.Scripting.ServerGameManager
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _ModificationSystem
		Type: ProjectM.ModificationSystem
		Offset in Defining Type: 0xC90
		Has Default: False

	Field: _DetectModificationLeaksSystem
		Type: ProjectM.DetectModificationLeaksSystem
		Offset in Defining Type: 0xC98
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0xCA0
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0xCA8
		Has Default: False

	Field: _CollisionSystem
		Type: ProjectM.CollisionSystem
		Offset in Defining Type: 0xCB0
		Has Default: False

	Field: _CollisionDetectionSystem
		Type: ProjectM.CollisionDetectionSystem_Base
		Offset in Defining Type: 0xCB8
		Has Default: False

	Field: _DistanceHits
		Type: Unity.Collections.NativeList`1<Unity.Physics.DistanceHit>
		Offset in Defining Type: 0xCC0
		Has Default: False

	Field: _ColliderCastHits
		Type: Unity.Collections.NativeList`1<Unity.Physics.ColliderCastHit>
		Offset in Defining Type: 0xCD0
		Has Default: False

	Field: _RayCastHits
		Type: Unity.Collections.NativeList`1<Unity.Physics.RaycastHit>
		Offset in Defining Type: 0xCE0
		Has Default: False

	Field: _CachedTeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0xCF0
		Has Default: False

	Field: _Names
		Type: System.Collections.Generic.List`1<System.String>
		Offset in Defining Type: 0xD00
		Has Default: False

	Field: _ServerTimeAccessor
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0xD08
		Has Default: False

	Field: _DebugSettingsAccessor
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0xD18
		Has Default: False

	Field: _BalanceSettingsAccessor
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0xD28
		Has Default: False

	Field: _DayNightCycleAccessor
		Type: SingletonAccessor`1<ProjectM.DayNightCycle>
		Offset in Defining Type: 0xD38
		Has Default: False

	Field: _HashedTypeToTypeLookup
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.Type>
		Offset in Defining Type: 0xD48
		Has Default: False

	Field: _TempEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0xD50
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022AC0F0
		Ram Offset 0x1822ad2f0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022ACD10
		Ram Offset 0x1822adf10
		Virtual Method Slot: 9

	Method: GetServerGameManager:
		Accessibility: Public
		Return Type: ProjectM.Scripting.ServerGameManager
		File Offset 0x022AC000
		Ram Offset 0x1822ad200
		Virtual Method Slot: 65535

	Method: CallGameplayCallbackFuncs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022A9EC0
		Ram Offset 0x1822ab0c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: scriptReference
			Type: ProjectM.ScriptMethodReference
			Default Value: 
		Parameter 2:
			Name: gameplayEvent
			Type: ProjectM.GameplayEvent
			Default Value: 
	Method: CallAbilityCastStartedCallbacks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022A9030
		Ram Offset 0x1822aa230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: data
			Type: ProjectM.AbilityCastStartedData
			Default Value: 
	Method: CallAbilityCastUpdateCallbacks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022A92A0
		Ram Offset 0x1822aa4a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: data
			Type: ProjectM.AbilityCastUpdateData
			Default Value: 
	Method: CallAbilityCastFinishedCallbacks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022A8DC0
		Ram Offset 0x1822a9fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: data
			Type: ProjectM.AbilityCastFinishedData
			Default Value: 
	Method: CallAbilityCastEndedCallbacks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022A8B50
		Ram Offset 0x1822a9d50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: data
			Type: ProjectM.AbilityCastEndedData
			Default Value: 
	Method: CallAbilityPostCastFinishedCallbacks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022A99F0
		Ram Offset 0x1822aabf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: data
			Type: ProjectM.AbilityCastFinishedData
			Default Value: 
	Method: CallAbilityPostCastEndedCallbacks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022A9780
		Ram Offset 0x1822aa980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: data
			Type: ProjectM.AbilityCastEndedData
			Default Value: 
	Method: CallAbilityInterruptedCallbacks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022A9510
		Ram Offset 0x1822aa710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: data
			Type: ProjectM.AbilityInterruptedData
			Default Value: 
	Method: CallSpawnFuncs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022AB220
		Ram Offset 0x1822ac420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: CallUpdateFuncs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022AB770
		Ram Offset 0x1822ac970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: CallDestroyFuncs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022A9C60
		Ram Offset 0x1822aae60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: CallOnTickFuncs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022AAE60
		Ram Offset 0x1822ac060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: CallMessageFuncs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022AA5C0
		Ram Offset 0x1822ab7c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: functionNameHash
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: AssertHasDependencies:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022A8A90
		Ram Offset 0x1822a9c90
		Virtual Method Slot: 65535

	Method: CallStatChangeCallbackFunction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022AB480
		Ram Offset 0x1822ac680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: functionHash
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: statChangeEvent
			Type: ProjectM.StatChangeEvent
			Default Value: 
	Method: CallTriggerCallbackFunction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022AB5F0
		Ram Offset 0x1822ac7f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: functionHash
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: hits
			Type: Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult>
			Default Value: 
	Method: CallScheduledFunction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022AB0C0
		Ram Offset 0x1822ac2c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: functionHash
			Type: System.Int32
			Default Value: 
	Method: CallGlobalDeathFunction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022AA440
		Ram Offset 0x1822ab640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: functionHash
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: deathEvents
			Type: Unity.Collections.NativeArray`1<ProjectM.DeathEvent>
			Default Value: 
	Method: CallOnKillFunction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022AA980
		Ram Offset 0x1822abb80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: functionHash
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: killed
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: killer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 4:
			Name: source
			Type: Unity.Entities.Entity
			Default Value: 
	Method: CallOnDeathFunction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022AA820
		Ram Offset 0x1822aba20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: functionHash
			Type: System.Int32
			Default Value: 
	Method: CallOnSpawnedFunction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022AACF0
		Ram Offset 0x1822abef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: functionHash
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: spawnedEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: CallGenericEventFunction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022AA2D0
		Ram Offset 0x1822ab4d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: functionHash
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: eventEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: CallOnPlacementResultFunction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022AAB10
		Ram Offset 0x1822abd10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: functionHash
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: placementResult
			Type: ProjectM.CastleBuilding.Placement.PlacementResult
			Default Value: 
	Method: SetFunctions:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022ADFB0
		Ram Offset 0x1822af1b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: name
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: type
			Type: System.Type
			Default Value: 
	Method: RegisterBaseClassesFromHotReload:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022AD550
		Ram Offset 0x1822ae750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGuidComponent
			Default Value: 
	Method: RegisterBaseClasses:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022AD990
		Ram Offset 0x1822aeb90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: prefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: hashedTypes
			Type: Unity.Collections.NativeArray`1<ProjectM.Scripting.HashedTypesBuffer>
			Default Value: 
	Method: RegisterType:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x022ADD90
		Ram Offset 0x1822aef90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: parentType
			Type: System.Type
			Default Value: 
		Parameter 2:
			Name: names
			Type: System.Collections.Generic.List`1<System.String>
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x022ACDD0
		Ram Offset 0x1822adfd0
		Virtual Method Slot: 13

	Method: PrepareDependencies:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022ACE80
		Ram Offset 0x1822ae080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: spawnCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
		Parameter 1:
			Name: destroyCommandBuffer
			Type: EntityCommandBufferSafe
			Default Value: 
	Method: FinalizeDependencies:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022ABD30
		Ram Offset 0x1822acf30
		Virtual Method Slot: 65535

	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x022AB9D0
		Ram Offset 0x1822acbd0
		Virtual Method Slot: 65535

	Method: GetTriggerFunctionHash:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x022AC090
		Ram Offset 0x1822ad290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: function
			Type: ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate
			Default Value: 
	Method: GetStatChangeFunctionHash:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x022AC030
		Ram Offset 0x1822ad230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: function
			Type: ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate
			Default Value: 
	Method: GetScheduledFunctionHash:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x022ABFA0
		Ram Offset 0x1822ad1a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: function
			Type: ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate
			Default Value: 
	Method: GetGlobalDeathFunctionHash:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x022ABDC0
		Ram Offset 0x1822acfc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: function
			Type: ProjectM.Scripting.ServerScriptMapper/GlobalDeathDelegate
			Default Value: 
	Method: GetOnKillFunctionHash:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x022ABE80
		Ram Offset 0x1822ad080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: function
			Type: ProjectM.Scripting.ServerScriptMapper/OnKillDelegate
			Default Value: 
	Method: GetOnDeathFunctionHash:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x022ABE20
		Ram Offset 0x1822ad020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: function
			Type: ProjectM.Scripting.ServerScriptMapper/OnDeathDelegate
			Default Value: 
	Method: GetOnSpawnedFunctionHash:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x022ABEE0
		Ram Offset 0x1822ad0e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: function
			Type: ProjectM.Scripting.ServerScriptMapper/OnSpawnedDelegate
			Default Value: 
	Method: GetGenericEventFunctionHash:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x022ABD60
		Ram Offset 0x1822acf60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: function
			Type: ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate
			Default Value: 
	Method: GetPlacementResultFunctionHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x022ABF40
		Ram Offset 0x1822ad140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: function
			Type: ProjectM.Scripting.ServerScriptMapper/OnPlacementResultDelegate
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
