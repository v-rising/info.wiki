Type: ProjectM.Shared.Systems.RemoveHybridRenderingFromServerPrefabsSystem:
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

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027992C0
		Ram Offset 0x18279a4c0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02799650
		Ram Offset 0x18279a850
		Virtual Method Slot: 13

	Method: RemoveHybridComponent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03FC09B0
		Ram Offset 0x183fc1bb0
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
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
