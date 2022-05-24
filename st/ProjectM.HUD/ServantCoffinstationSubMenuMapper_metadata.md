Type: ProjectM.UI.ServantCoffinstationSubMenuMapper:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.ServantCoffinstationSubMenuMapper/ServantCoffinstationTarget
		ProjectM.UI.ServantCoffinstationSubMenuMapper/<>c__DisplayClass24_0
		ProjectM.UI.ServantCoffinstationSubMenuMapper/<>c__DisplayClass27_0
		ProjectM.UI.ServantCoffinstationSubMenuMapper/<>c__DisplayClass28_0
		ProjectM.UI.ServantCoffinstationSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Menu
		Type: ProjectM.UI.ServantCoffinstationSubMenu
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _MenuEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _CurveCollection
		Type: ProjectM.CurveCollectionSystem
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _ChangeNamePopup
		Type: ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _TerminatePopup
		Type: ProjectM.UI.ServantCoffinstationSubMenu_TerminatePopup
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _BonusDatas
		Type: System.Collections.Generic.List`1<ProjectM.UI.StationBonusEntry/Data>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _ServantPerkCollectionAccessor
		Type: SingletonAccessor`1<ProjectM.ServantPerkCollectionSingleton>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _ServerTimeAccessor
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _ServantMissionSettingsAccessor
		Type: SingletonAccessor`1<ProjectM.ServantMissionSettingsSingleton>
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _ServantPerkCollectionEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _ServantGender
		Type: ProjectM.GenderType
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _Random
		Type: Unity.Mathematics.Random
		Offset in Defining Type: 0xB4
		Has Default: False

	Field: _InitializedName
		Type: System.Boolean
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _SingletonEntityQuery_LocalUser_19
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD8
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01694F80
		Ram Offset 0x181695b80
		Virtual Method Slot: 5

	Method: TryGetLocalPlayer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0169A5B0
		Ram Offset 0x18169b1b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: localUser
			Type: Unity.Entities.Entity
			Default Value: 
	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01695230
		Ram Offset 0x181695e30
		Virtual Method Slot: 6

	Method: SetRandomServantName:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01699CE0
		Ram Offset 0x18169a8e0
		Virtual Method Slot: 65535

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01695560
		Ram Offset 0x181696160
		Virtual Method Slot: 7

	Method: HandleActionBoxButtonClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01694200
		Ram Offset 0x181694e00
		Virtual Method Slot: 65535

	Method: HandleLargeButtonClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x016944A0
		Ram Offset 0x1816950a0
		Virtual Method Slot: 65535

	Method: HandleSmallButton0Clicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01694670
		Ram Offset 0x181695270
		Virtual Method Slot: 65535

	Method: HandleSmallButton1Clicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01694750
		Ram Offset 0x181695350
		Virtual Method Slot: 65535

	Method: HandleEditNameClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01694380
		Ram Offset 0x181694f80
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x016956A0
		Ram Offset 0x1816962a0
		Virtual Method Slot: 13

	Method: HasFueledCastleHeartConnection:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01694870
		Ram Offset 0x181695470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: coffinEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: IsConnectedServantOnMission:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x016949C0
		Ram Offset 0x1816955c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: station
			Type: ProjectM.ServantCoffinstation
			Default Value: 
		Parameter 1:
			Name: settings
			Type: ProjectM.ServantMissionSettingsSingleton
			Default Value: 
		Parameter 2:
			Name: missionCompleteTime
			Type: System.Double
			Default Value: 
	Method: SetBasicPerkInfo:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01699C00
		Ram Offset 0x18169a800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: perk
			Type: ProjectM.ManagedPerkData
			Default Value: 
		Parameter 1:
			Name: hasData
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: info
			Type: ProjectM.UI.ServantCoffinstationSubMenu/BasicPerkInfo
			Default Value: 
	Method: TryGetUnitName:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0169AA00
		Ram Offset 0x18169b600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unit
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: result
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: TryGetManagedUnitBloodTypeData:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0169A6D0
		Ram Offset 0x18169b2d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unit
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: result
			Type: ProjectM.UI.ManagedUnitBloodTypeData
			Default Value: 
	Method: TryFindFactionPerk:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0169A060
		Ram Offset 0x18169ac60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unitEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: result
			Type: ProjectM.ManagedPerkData
			Default Value: 
		Parameter 2:
			Name: factionName
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 3:
			Name: factionPerkEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryFindBloodTypePerk:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01699D30
		Ram Offset 0x18169a930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unitEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: result
			Type: ProjectM.ManagedPerkData
			Default Value: 
		Parameter 2:
			Name: bloodTypePerkEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: UpdateCost:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0169B100
		Ram Offset 0x18169bd00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: item
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: amount
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: uiEntry
			Type: ProjectM.UI.WorkstationRequirementEntry
			Default Value: 
	Method: UpdateConvertCost:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0169AFE0
		Ram Offset 0x18169bbe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: servantPrefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: serverDebugSettings
			Type: ProjectM.SyncedServerDebugSettings
			Default Value: 
	Method: UpdateReviveCost:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0169B2D0
		Ram Offset 0x18169bed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: servantPrefab
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: serverDebugSettings
			Type: ProjectM.SyncedServerDebugSettings
			Default Value: 
	Method: TryGetFollower:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0169A470
		Ram Offset 0x18169b070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: result
			Type: Unity.Entities.Entity
			Default Value: 
	Method: IsInAnyState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01694CA0
		Ram Offset 0x1816958a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: station
			Type: ProjectM.ServantCoffinstation
			Default Value: 
		Parameter 1:
			Name: states
			Type: ProjectM.ServantCoffinState[]
			Default Value: 
	Method: TryGetStation:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0169A870
		Ram Offset 0x18169b470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: ProjectM.ServantCoffinstation
			Default Value: 
	Method: TryGetServantPortraitData:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0169A7D0
		Ram Offset 0x18169b3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: result
			Type: ProjectM.Portrait.ServantPortraitData
			Default Value: 
	Method: AnyInputFieldFocused:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x016940D0
		Ram Offset 0x181694cd0
		Virtual Method Slot: 65535

	Method: GetTargetWorkstationEntity:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x016941A0
		Ram Offset 0x181694da0
		Virtual Method Slot: 65535

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01694120
		Ram Offset 0x181694d20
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
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0169B460
		Ram Offset 0x18169c060
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__21_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0169AAA0
		Ram Offset 0x18169b6a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: menu
			Type: ProjectM.UI.ServantCoffinstationSubMenu
			Default Value: 
	Method: <OnStartRunning>b__21_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0169AE30
		Ram Offset 0x18169ba30
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01694D00
		Ram Offset 0x181695900
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0169AE80
		Ram Offset 0x18169ba80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 