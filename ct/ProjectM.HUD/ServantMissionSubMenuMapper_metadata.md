Type: ProjectM.UI.ServantMissionSubMenuMapper:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.ServantMissionSubMenuMapper/<>c
		ProjectM.UI.ServantMissionSubMenuMapper/<>c__DisplayClass23_0
		ProjectM.UI.ServantMissionSubMenuMapper/<>c__DisplayClass25_0
		ProjectM.UI.ServantMissionSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0
		ProjectM.UI.ServantMissionSubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _MissionPerkEntryDatas
		Type: System.Collections.Generic.List`1<MissionPerkEntry/Data>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _MissionServantEntryDatas
		Type: System.Collections.Generic.List`1<MissionServantEntry/Data>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _AllServantEntryDatas
		Type: System.Collections.Generic.List`1<ServantSelectEntry/Data>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _MissionLootResultEntryDatas
		Type: System.Collections.Generic.List`1<MissionLootResultEntry/Data>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _SelectedMissionData
		Type: System.Nullable`1<ProjectM.MissionData>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _ThroneTarget
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: _ServantList
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _CachedTeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _ServantMissionSettingsAccessor
		Type: SingletonAccessor`1<ProjectM.ServantMissionSettingsSingleton>
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _ServerTimeAccessor
		Type: SingletonAccessor`1<ProjectM.ServerTime>
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _BalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _ServantMissionSubMenu
		Type: ProjectM.UI.ServantMissionSubMenu
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x100
		Has Default: False

	Field: _SingletonEntityQuery_LocalUser_22
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x108
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0237D690
		Ram Offset 0x18237e890
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0237D860
		Ram Offset 0x18237ea60
		Virtual Method Slot: 9

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0237DCD0
		Ram Offset 0x18237eed0
		Virtual Method Slot: 7

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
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
		File Offset 0x0237CDE0
		Ram Offset 0x18237dfe0
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: TryGetLocalPlayer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0237E860
		Ram Offset 0x18237fa60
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
		File Offset 0x0237D910
		Ram Offset 0x18237eb10
		Virtual Method Slot: 6

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0237DD00
		Ram Offset 0x18237ef00
		Virtual Method Slot: 13

	Method: Update_Tooltips:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02381FD0
		Ram Offset 0x1823831d0
		Virtual Method Slot: 65535

	Method: Update_AllServants:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0237F420
		Ram Offset 0x182380620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: serverTime
			Type: System.Double
			Default Value: 
	Method: TryGetConnectedStation:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0237E700
		Ram Offset 0x18237f900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: servantEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: result
			Type: ProjectM.ServantCoffinstation
			Default Value: 
	Method: GetServantState:
		Accessibility: Private
		Return Type: ServantSelectEntry/State
		File Offset 0x0237C780
		Ram Offset 0x18237d980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: throne
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: servantEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: station
			Type: ProjectM.ServantCoffinstation
			Default Value: 
		Parameter 3:
			Name: serverTime
			Type: System.Double
			Default Value: 
		Parameter 4:
			Name: recuperateTimeLeft
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: injury
			Type: ProjectM.ManagedMissionInjureDataAsset
			Default Value: 
	Method: GetSendServants:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0237C630
		Ram Offset 0x18237d830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: missionServantEntryDatas
			Type: System.Collections.Generic.List`1<MissionServantEntry/Data>
			Default Value: 
		Parameter 1:
			Name: servant1
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: servant2
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: servant3
			Type: Unity.Entities.Entity
			Default Value: 
	Method: Update_MissionSuccessChance:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02380D30
		Ram Offset 0x182381f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: servantMissionSettings
			Type: ProjectM.ServantMissionSettingsSingleton
			Default Value: 
		Parameter 1:
			Name: servantMissionSetting
			Type: ProjectM.ServantMissionSetting
			Default Value: 
		Parameter 2:
			Name: perkLootBonus
			Type: System.Single
			Default Value: 
	Method: Update_LootResult:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0237FE50
		Ram Offset 0x182381050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: menu
			Type: ProjectM.UI.ServantMissionSubMenu
			Default Value: 
		Parameter 1:
			Name: prefabMapping
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: servantMissionSettings
			Type: ProjectM.ServantMissionSettingsSingleton
			Default Value: 
		Parameter 3:
			Name: servantMissionSetting
			Type: ProjectM.ServantMissionSetting
			Default Value: 
		Parameter 4:
			Name: perkDropBonus
			Type: System.Single
			Default Value: 
		Parameter 5:
			Name: gameBalanceSetting
			Type: ProjectM.ServerGameBalanceSettings
			Default Value: 
	Method: Update_MissionLengthSlider:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02380850
		Ram Offset 0x182381a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: menu
			Type: ProjectM.UI.ServantMissionSubMenu
			Default Value: 
		Parameter 1:
			Name: servantMissionSettingsBuffer
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.ServantMissionSetting>
			Default Value: 
		Parameter 2:
			Name: servantMissionSetting
			Type: ProjectM.ServantMissionSetting
			Default Value: 
	Method: Update_SelectedMission:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x023814C0
		Ram Offset 0x1823826c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: menu
			Type: ProjectM.UI.ServantMissionSubMenu
			Default Value: 
		Parameter 1:
			Name: newMission
			Type: System.Boolean
			Default Value: 
	Method: HasAssignedServantWithPerk:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0237D000
		Ram Offset 0x18237e200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: perkId
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: Update_Servants:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02381DB0
		Ram Offset 0x182382fb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: menu
			Type: ProjectM.UI.ServantMissionSubMenu
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023827F0
		Ram Offset 0x1823839f0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__22_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0237E980
		Ram Offset 0x18237fb80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: menu
			Type: ProjectM.UI.ServantMissionSubMenu
			Default Value: 
	Method: <OnStartRunning>b__22_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0237EA20
		Ram Offset 0x18237fc20
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__22_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0237EC40
		Ram Offset 0x18237fe40
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__22_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0237F060
		Ram Offset 0x182380260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemIndex
			Type: System.Int32
			Default Value: 
	Method: <OnStartRunning>b__22_5:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0237F0C0
		Ram Offset 0x1823802c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entryIndex
			Type: System.Int32
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0237D240
		Ram Offset 0x18237e440
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0237F160
		Ram Offset 0x182380360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0237F2C0
		Ram Offset 0x1823804c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000B10$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0237D1F0
		Ram Offset 0x18237e3f0
		Virtual Method Slot: 65535
