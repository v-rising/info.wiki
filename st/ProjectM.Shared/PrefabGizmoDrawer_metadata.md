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
		File Offset 0x00DE3E90
		Ram Offset 0x180de4a90
		Virtual Method Slot: 65535

	Method: get_InPrefabPreviewForOtherTarget:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x011FFD60
		Ram Offset 0x181200960
		Virtual Method Slot: 65535

	Method: get_InPrefabStageForThisTarget:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x011FFD70
		Ram Offset 0x181200970
		Virtual Method Slot: 65535

	Method: get_Prefab:
		Accessibility: Public
		Return Type: ProjectM.PrefabGuidComponent
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: set_Prefab:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011FFD80
		Ram Offset 0x181200980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.PrefabGuidComponent
			Default Value: 
	Method: ResetEntityPreview:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011FF490
		Ram Offset 0x181200090
		Virtual Method Slot: 65535

	Method: Update_Step1_StageState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: Update_Step2:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011FF760
		Ram Offset 0x181200360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: RecalculateGizmoPositions:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x011FF060
		Ram Offset 0x1811ffc60
		Virtual Method Slot: 65535

	Method: UpdateGizmoCache:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x011FF580
		Ram Offset 0x181200180
		Virtual Method Slot: 65535

	Method: OnDisable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011FF030
		Ram Offset 0x1811ffc30
		Virtual Method Slot: 65535

	Method: OnDrawGizmos:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: IsNaN:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x011FEFE0
		Ram Offset 0x1811ffbe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: q
			Type: UnityEngine.Quaternion
			Default Value: 
	Method: OnDrawGizmosSelected:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: TryGetWorld:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x011FF520
		Ram Offset 0x181200120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x011FFCE0
		Ram Offset 0x1812008e0
		Virtual Method Slot: 65535
