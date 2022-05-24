Type: ProjectM.Shared.Systems.ServantMissionUpdateSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Shared.Systems.ServantMissionUpdateSystem/<>c__DisplayClass11_0
		ProjectM.Shared.Systems.ServantMissionUpdateSystem/ProjectM.Shared.Systems.<>c__DisplayClass_FinishMissionJob

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _PostUpdateBarrier
		Type: ProjectM.PostUpdateBarrier
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _ServantList
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _CachedTeamsChecked
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _ServantMissionSettingsAccessor
		Type: SingletonAccessor`1<ProjectM.ServantMissionSettingsSingleton>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _BalanceSettings
		Type: SingletonAccessor`1<ProjectM.ServerGameBalanceSettings>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _ServantsToDebuff
		Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: <>FinishMissionJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <>FinishMissionJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _SingletonEntityQuery_ServerTime_48
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xA0
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E59060
		Ram Offset 0x181e5a260
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E59260
		Ram Offset 0x181e5a460
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E59300
		Ram Offset 0x181e5a500
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01E58E40
		Ram Offset 0x181e5a040
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForFinishMissionJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x01E598C0
		Ram Offset 0x181e5aac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 