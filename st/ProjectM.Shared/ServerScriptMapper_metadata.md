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
		File Offset 0x00BC8880
		Ram Offset 0x180bc9480
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00BC94A0
		Ram Offset 0x180bca0a0
		Virtual Method Slot: 9

	Method: GetServerGameManager:
		Accessibility: Public
		Return Type: ProjectM.Scripting.ServerGameManager
		File Offset 0x00BC8790
		Ram Offset 0x180bc9390
		Virtual Method Slot: 65535

	Method: CallGameplayCallbackFuncs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BC6650
		Ram Offset 0x180bc7250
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
		File Offset 0x00BC57C0
		Ram Offset 0x180bc63c0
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
		File Offset 0x00BC5A30
		Ram Offset 0x180bc6630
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
		File Offset 0x00BC5550
		Ram Offset 0x180bc6150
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
		File Offset 0x00BC52E0
		Ram Offset 0x180bc5ee0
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
		File Offset 0x00BC6180
		Ram Offset 0x180bc6d80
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
		File Offset 0x00BC5F10
		Ram Offset 0x180bc6b10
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
		File Offset 0x00BC5CA0
		Ram Offset 0x180bc68a0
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
		File Offset 0x00BC79B0
		Ram Offset 0x180bc85b0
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
		File Offset 0x00BC7F00
		Ram Offset 0x180bc8b00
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
		File Offset 0x00BC63F0
		Ram Offset 0x180bc6ff0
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
		File Offset 0x00BC75F0
		Ram Offset 0x180bc81f0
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
		File Offset 0x00BC6D50
		Ram Offset 0x180bc7950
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
		File Offset 0x00BC5220
		Ram Offset 0x180bc5e20
		Virtual Method Slot: 65535

	Method: CallStatChangeCallbackFunction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BC7C10
		Ram Offset 0x180bc8810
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
		File Offset 0x00BC7D80
		Ram Offset 0x180bc8980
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
		File Offset 0x00BC7850
		Ram Offset 0x180bc8450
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
		File Offset 0x00BC6BD0
		Ram Offset 0x180bc77d0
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
		File Offset 0x00BC7110
		Ram Offset 0x180bc7d10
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
		File Offset 0x00BC6FB0
		Ram Offset 0x180bc7bb0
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
		File Offset 0x00BC7480
		Ram Offset 0x180bc8080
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
		File Offset 0x00BC6A60
		Ram Offset 0x180bc7660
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
		File Offset 0x00BC72A0
		Ram Offset 0x180bc7ea0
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
		File Offset 0x00BCA740
		Ram Offset 0x180bcb340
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
		File Offset 0x00BC9CE0
		Ram Offset 0x180bca8e0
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
		File Offset 0x00BCA120
		Ram Offset 0x180bcad20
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
		File Offset 0x00BCA520
		Ram Offset 0x180bcb120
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
		File Offset 0x00BC9560
		Ram Offset 0x180bca160
		Virtual Method Slot: 13

	Method: PrepareDependencies:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BC9610
		Ram Offset 0x180bca210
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
		File Offset 0x00BC84C0
		Ram Offset 0x180bc90c0
		Virtual Method Slot: 65535

	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BC8160
		Ram Offset 0x180bc8d60
		Virtual Method Slot: 65535

	Method: GetTriggerFunctionHash:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x00BC8820
		Ram Offset 0x180bc9420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: function
			Type: ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate
			Default Value: 
	Method: GetStatChangeFunctionHash:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x00BC87C0
		Ram Offset 0x180bc93c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: function
			Type: ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate
			Default Value: 
	Method: GetScheduledFunctionHash:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x00BC8730
		Ram Offset 0x180bc9330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: function
			Type: ProjectM.Scripting.ServerScriptMapper/ScheduledFunctionDelegate
			Default Value: 
	Method: GetGlobalDeathFunctionHash:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x00BC8550
		Ram Offset 0x180bc9150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: function
			Type: ProjectM.Scripting.ServerScriptMapper/GlobalDeathDelegate
			Default Value: 
	Method: GetOnKillFunctionHash:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x00BC8610
		Ram Offset 0x180bc9210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: function
			Type: ProjectM.Scripting.ServerScriptMapper/OnKillDelegate
			Default Value: 
	Method: GetOnDeathFunctionHash:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x00BC85B0
		Ram Offset 0x180bc91b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: function
			Type: ProjectM.Scripting.ServerScriptMapper/OnDeathDelegate
			Default Value: 
	Method: GetOnSpawnedFunctionHash:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x00BC8670
		Ram Offset 0x180bc9270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: function
			Type: ProjectM.Scripting.ServerScriptMapper/OnSpawnedDelegate
			Default Value: 
	Method: GetGenericEventFunctionHash:
		Accessibility: Assembly
		Return Type: System.Int32
		File Offset 0x00BC84F0
		Ram Offset 0x180bc90f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: function
			Type: ProjectM.Scripting.ServerScriptMapper/GenericEventDelegate
			Default Value: 
	Method: GetPlacementResultFunctionHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00BC86D0
		Ram Offset 0x180bc92d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: function
			Type: ProjectM.Scripting.ServerScriptMapper/OnPlacementResultDelegate
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
