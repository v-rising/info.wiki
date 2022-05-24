Type: ProjectM.ServantPowerSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.ServantPowerSystem/<>c__DisplayClass2_0
		ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantPower
		ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantHealthAndDamage

	Field: _CurveCollection
		Type: ProjectM.CurveCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: <>UpdateServantPower_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: <>UpdateServantPower_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>UpdateServantHealthAndDamage_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>UpdateServantHealthAndDamage_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0279B640
		Ram Offset 0x18279c840
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0279B6A0
		Ram Offset 0x18279c8a0
		Virtual Method Slot: 13

	Method: GetItemLevel:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x0279B160
		Ram Offset 0x18279c360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemEntity
			Type: ProjectM.NetworkedEntity
			Default Value: 
		Parameter 1:
			Name: weaponLevels
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.WeaponLevelSource>
			Default Value: 
		Parameter 2:
			Name: armorLevels
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.ArmorLevelSource>
			Default Value: 
		Parameter 3:
			Name: spellLevels
			Type: Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellLevelSource>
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
		File Offset 0x0279B360
		Ram Offset 0x18279c560
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForUpdateServantPower_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0279BC60
		Ram Offset 0x18279ce60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateServantHealthAndDamage_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0279BA20
		Ram Offset 0x18279cc20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_UpdateServantPower_RunWithoutJobSystem_0000002E$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0279B310
		Ram Offset 0x18279c510
		Virtual Method Slot: 65535
