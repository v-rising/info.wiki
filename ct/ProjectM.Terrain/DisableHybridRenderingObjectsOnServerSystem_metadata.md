Type: ProjectM.Terrain.DisableHybridRenderingObjectsOnServerSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _VolumeQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _VolumeBoxColliderQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _VolumeSphereColliderQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _HDLightQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _LightQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _SingletonEntityQuery_LoadToTargetWorld_0
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x68
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x032DE520
		Ram Offset 0x1832df720
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x032DE7F0
		Ram Offset 0x1832df9f0
		Virtual Method Slot: 13

	Method: RemoveHybridComponent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029BA640
		Ram Offset 0x1829bb840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: query
			Type: Unity.Entities.EntityQuery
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
		File Offset 0x032DE470
		Ram Offset 0x1832df670
		Virtual Method Slot: 4
