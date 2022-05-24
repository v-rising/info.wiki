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
		File Offset 0x0140CE40
		Ram Offset 0x18140da40
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0140CEE0
		Ram Offset 0x18140dae0
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0140CD30
		Ram Offset 0x18140d930
		Virtual Method Slot: 4
