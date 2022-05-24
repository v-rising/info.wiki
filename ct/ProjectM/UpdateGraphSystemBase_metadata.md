Type: ProjectM.Sequencer.UpdateGraphSystemBase:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.UpdateGraphSystemBase/RunGraphJob

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _CurveCollectionSystem
		Type: ProjectM.CurveCollectionSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _MouseWorldPositionSystem
		Type: ProjectM.MouseWorldPositionSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _HybridModelBoneSystem
		Type: ProjectM.Hybrid.HybridModelBoneSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _SingletonEntityQuery_LocalControlled_40
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _SingletonEntityQuery_CameraTarget_41
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Method: GetPlaybackType:
		Accessibility: Family
		Return Type: Stunlock.Sequencer.GraphPlaybackType
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 14

	Method: GetEntityQuery:
		Accessibility: Family
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 15

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DCDE30
		Ram Offset 0x181dcf030
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01DCDF40
		Ram Offset 0x181dcf140
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x01DCDD20
		Ram Offset 0x181dcef20
		Virtual Method Slot: 4
