Type: ProjectM.Sequencer.MaterialChangeSystem_Hybrid:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.MaterialChangeSystem_Hybrid/GameObjectMaterialChange
		ProjectM.Sequencer.MaterialChangeSystem_Hybrid/ReplacedMaterial
		ProjectM.Sequencer.MaterialChangeSystem_Hybrid/RendererForThisFrame
		ProjectM.Sequencer.MaterialChangeSystem_Hybrid/RendererInstanceId

	Field: _HybridModelSystem
		Type: ProjectM.Hybrid.HybridModelSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _GameObjectMaterialChanges
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Hybrid/GameObjectMaterialChange>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _CachedRenderers
		Type: System.Collections.Generic.List`1<UnityEngine.Renderer>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _ReplacedMaterialsForRenderer
		Type: System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Sequencer.MaterialChangeSystem_Hybrid/ReplacedMaterial>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _MaterialPool
		Type: ProjectM.Sequencer.MaterialPool
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _ThisFrameRenderers
		Type: System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Sequencer.MaterialChangeSystem_Hybrid/RendererForThisFrame>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _RendererUsedLastFrame
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Hybrid/RendererInstanceId>
		Offset in Defining Type: 0x48
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02EFEC70
		Ram Offset 0x182effe70
		Virtual Method Slot: 5

	Method: AddMaterialChange:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02EFEA00
		Ram Offset 0x182effc00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: material
			Type: UnityEngine.Material
			Default Value: 
		Parameter 2:
			Name: rendererMask
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: importance
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: copyNormalMap
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: copyBaseMap
			Type: System.Boolean
			Default Value: 
		Parameter 6:
			Name: shadowCastingMode
			Type: UnityEngine.Rendering.ShadowCastingMode
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02EFEE70
		Ram Offset 0x182f00070
		Virtual Method Slot: 13

	Method: RestoreMaterialsForRenderer:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02EFF900
		Ram Offset 0x182f00b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instanceId
			Type: System.Int32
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
