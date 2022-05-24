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
		File Offset 0x030B2550
		Ram Offset 0x1830b3750
		Virtual Method Slot: 5

	Method: TryGetLocalPlayer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x030B7B80
		Ram Offset 0x1830b8d80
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
		File Offset 0x030B2800
		Ram Offset 0x1830b3a00
		Virtual Method Slot: 6

	Method: SetRandomServantName:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x030B72B0
		Ram Offset 0x1830b84b0
		Virtual Method Slot: 65535

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x030B2B30
		Ram Offset 0x1830b3d30
		Virtual Method Slot: 7

	Method: HandleActionBoxButtonClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x030B17D0
		Ram Offset 0x1830b29d0
		Virtual Method Slot: 65535

	Method: HandleLargeButtonClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x030B1A70
		Ram Offset 0x1830b2c70
		Virtual Method Slot: 65535

	Method: HandleSmallButton0Clicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x030B1C40
		Ram Offset 0x1830b2e40
		Virtual Method Slot: 65535

	Method: HandleSmallButton1Clicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x030B1D20
		Ram Offset 0x1830b2f20
		Virtual Method Slot: 65535

	Method: HandleEditNameClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x030B1950
		Ram Offset 0x1830b2b50
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x030B2C70
		Ram Offset 0x1830b3e70
		Virtual Method Slot: 13

	Method: HasFueledCastleHeartConnection:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x030B1E40
		Ram Offset 0x1830b3040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: coffinEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: IsConnectedServantOnMission:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x030B1F90
		Ram Offset 0x1830b3190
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
		File Offset 0x030B71D0
		Ram Offset 0x1830b83d0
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
		File Offset 0x030B7FD0
		Ram Offset 0x1830b91d0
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
		File Offset 0x030B7CA0
		Ram Offset 0x1830b8ea0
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
		File Offset 0x030B7630
		Ram Offset 0x1830b8830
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
		File Offset 0x030B7300
		Ram Offset 0x1830b8500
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
		File Offset 0x030B86D0
		Ram Offset 0x1830b98d0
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
		File Offset 0x030B85B0
		Ram Offset 0x1830b97b0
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
		File Offset 0x030B88A0
		Ram Offset 0x1830b9aa0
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
		File Offset 0x030B7A40
		Ram Offset 0x1830b8c40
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
		File Offset 0x030B2270
		Ram Offset 0x1830b3470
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
		File Offset 0x030B7E40
		Ram Offset 0x1830b9040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: ProjectM.ServantCoffinstation
			Default Value: 
	Method: TryGetServantPortraitData:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x030B7DA0
		Ram Offset 0x1830b8fa0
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
		File Offset 0x030B16A0
		Ram Offset 0x1830b28a0
		Virtual Method Slot: 65535

	Method: GetTargetWorkstationEntity:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x030B1770
		Ram Offset 0x1830b2970
		Virtual Method Slot: 65535

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x030B16F0
		Ram Offset 0x1830b28f0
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
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x030B8A30
		Ram Offset 0x1830b9c30
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__21_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x030B8070
		Ram Offset 0x1830b9270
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
		File Offset 0x030B8400
		Ram Offset 0x1830b9600
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x030B22D0
		Ram Offset 0x1830b34d0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x030B8450
		Ram Offset 0x1830b9650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 