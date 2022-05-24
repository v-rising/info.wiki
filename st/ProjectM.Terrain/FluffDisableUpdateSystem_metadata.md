Type: ProjectM.Terrain.FluffDisableUpdateSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _RenderedBatchedFluffQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ShouldDisableFluffUpdate
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ShouldDisableFluffSetting
		Type: System.Boolean
		Offset in Defining Type: 0x29
		Has Default: False

	Field: _SingletonEntityQuery_DisableFluffSingleton_7
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x018114A0
		Ram Offset 0x1818120a0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01811580
		Ram Offset 0x181812180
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
		File Offset 0x018113F0
		Ram Offset 0x181811ff0
		Virtual Method Slot: 4
