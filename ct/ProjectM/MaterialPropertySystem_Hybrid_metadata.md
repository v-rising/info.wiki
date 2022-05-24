Type: ProjectM.Sequencer.MaterialPropertySystem_Hybrid:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.MaterialPropertySystem_Hybrid/HybridRendererAndDataIndex

	Field: _HybridModelSystem
		Type: ProjectM.Hybrid.HybridModelSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _HybridRendererAndDataIndex
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialPropertySystem_Hybrid/HybridRendererAndDataIndex>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ChangeData
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.ChangeData>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _CachedBlocks
		Type: UnityEngine.MaterialPropertyBlock[]
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _UsedThisFrame
		Type: System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _UsedLastFrame
		Type: System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _Renderers
		Type: System.Collections.Generic.List`1<UnityEngine.Renderer>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _Masks
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02F01640
		Ram Offset 0x182f02840
		Virtual Method Slot: 5

	Method: AddChange:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02F01330
		Ram Offset 0x182f02530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: importance
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: change
			Type: ProjectM.Sequencer.ChangeData
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02F01930
		Ram Offset 0x182f02b30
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
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
