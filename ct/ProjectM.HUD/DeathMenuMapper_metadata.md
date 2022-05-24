Type: ProjectM.UI.DeathMenuMapper:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.DeathMenuMapper/<>c__DisplayClass20_0
		ProjectM.UI.DeathMenuMapper/<>c__DisplayClass21_0
		ProjectM.UI.DeathMenuMapper/<>c__DisplayClass22_0
		ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0
		ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_HasSpawnPoints_LambdaJob0
		ProjectM.UI.DeathMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateDeathMenu

	Field: _RequiredQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _CanRespawn
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _ValueKeyValue
		Type: StunLocalization.LocalizedKeyValue
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _ButtonKeyValue
		Type: StunLocalization.LocalizedKeyValue
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _ServerSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _ServerDebugSettings
		Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: _BalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: _ServerTimeAccessor
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: _ShowSpawnPopup
		Type: System.Boolean
		Offset in Defining Type: 0x108
		Has Default: False

	Field: _Menu
		Type: ProjectM.UI.DeathMenu
		Offset in Defining Type: 0x110
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x118
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x120
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x130
		Has Default: False

	Field: <>HasSpawnPoints_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x138
		Has Default: False

	Field: <>HasSpawnPoints_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x148
		Has Default: False

	Field: <>UpdateDeathMenu_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x150
		Has Default: False

	Field: <>UpdateDeathMenu_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x160
		Has Default: False

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D95340
		Ram Offset 0x182d96540
		Virtual Method Slot: 14

		Parameter 0:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 1:
			Name: keyFlags
			Type: ProjectM.InputFlag
			Default Value: 
		Parameter 2:
			Name: analogFlags
			Type: ProjectM.AnalogInput
			Default Value: 
	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D95370
		Ram Offset 0x182d96570
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: SendSpawnEvent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D974F0
		Ram Offset 0x182d986f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: selectionIndex
			Type: System.Int32
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D96940
		Ram Offset 0x182d97b40
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D96BE0
		Ram Offset 0x182d97de0
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E08C80
		Ram Offset 0x181e09e80
		Virtual Method Slot: 7

	Method: HasSpawnPoints:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D95500
		Ram Offset 0x182d96700
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D96D70
		Ram Offset 0x182d97f70
		Virtual Method Slot: 13

	Method: NeedToDoThisBecauseOtherwiseWeGetInvalidILCodeException:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D95760
		Ram Offset 0x182d96960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: deathMenu
			Type: ProjectM.UI.DeathMenu
			Default Value: 
		Parameter 2:
			Name: serverTime
			Type: System.Double
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__18_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D97560
		Ram Offset 0x182d98760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: menu
			Type: ProjectM.UI.DeathMenu
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x02D96390
		Ram Offset 0x182d97590
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02D97790
		Ram Offset 0x182d98990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForHasSpawnPoints_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02D975C0
		Ram Offset 0x182d987c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateDeathMenu_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02D978F0
		Ram Offset 0x182d98af0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 