Type: ProjectM.PrefabGizmoDrawer:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		ProjectM.PrefabGizmoDrawer/CachedGizmo

	Field: _PreviewWorld
		Type: Unity.Entities.World
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _PreviewEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Prefab
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _Cache
		Type: System.Collections.Generic.List`1<ProjectM.PrefabGizmoDrawer/CachedGizmo>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _IsInPrefabIsolationMode
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _InPrefabPreviewForOtherTarget
		Type: System.Boolean
		Offset in Defining Type: 0x31
		Has Default: False

	Field: _InPrefabStageForThisTarget
		Type: System.Boolean
		Offset in Defining Type: 0x32
		Has Default: False

	Field: _HasWorld
		Type: System.Boolean
		Offset in Defining Type: 0x33
		Has Default: False

	Field: _HasEntityPrefab
		Type: System.Boolean
		Offset in Defining Type: 0x34
		Has Default: False

	Field: _CurrentTransformLocalToWorld
		Type: UnityEngine.Matrix4x4
		Offset in Defining Type: 0x38
		Has Default: False

	Method: get_IsInPrefabIsolationMode:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D40310
		Ram Offset 0x180d41510
		Virtual Method Slot: 65535

	Method: get_InPrefabPreviewForOtherTarget:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00DF27B0
		Ram Offset 0x180df39b0
		Virtual Method Slot: 65535

	Method: get_InPrefabStageForThisTarget:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02BC96B0
		Ram Offset 0x182bca8b0
		Virtual Method Slot: 65535

	Method: get_Prefab:
		Accessibility: Public
		Return Type: ProjectM.PrefabGuidComponent
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: set_Prefab:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BC96C0
		Ram Offset 0x182bca8c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.PrefabGuidComponent
			Default Value: 
	Method: ResetEntityPreview:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BC8DE0
		Ram Offset 0x182bc9fe0
		Virtual Method Slot: 65535

	Method: Update_Step1_StageState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: Update_Step2:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BC90B0
		Ram Offset 0x182bca2b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: RecalculateGizmoPositions:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BC89B0
		Ram Offset 0x182bc9bb0
		Virtual Method Slot: 65535

	Method: UpdateGizmoCache:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02BC8ED0
		Ram Offset 0x182bca0d0
		Virtual Method Slot: 65535

	Method: OnDisable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BC8980
		Ram Offset 0x182bc9b80
		Virtual Method Slot: 65535

	Method: OnDrawGizmos:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: IsNaN:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02BC8930
		Ram Offset 0x182bc9b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: q
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: OnDrawGizmosSelected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: TryGetWorld:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02BC8E70
		Ram Offset 0x182bca070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BC9630
		Ram Offset 0x182bca830
		Virtual Method Slot: 65535
