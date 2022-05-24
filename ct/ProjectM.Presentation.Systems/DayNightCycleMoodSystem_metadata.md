Type: ProjectM.Gameplay.Systems.DayNightCycleMoodSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Static Field: IS_NIGHT_PARAMETER
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: global_is_night

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _StudioManagerSystem
		Type: ProjectM.Audio.StudioManagerSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _SingletonEntityQuery_LocalUser_3
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _SingletonEntityQuery_DayNightCycle_4
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D53E40
		Ram Offset 0x182d55040
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02D53EE0
		Ram Offset 0x182d550e0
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
		File Offset 0x02D53D30
		Ram Offset 0x182d54f30
		Virtual Method Slot: 4
