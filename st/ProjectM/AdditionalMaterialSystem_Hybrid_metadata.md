Type: ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/ReplacedMaterial
		ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/HybridRendererAndInstanceId
		ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/GameObjectMaterialChange

	Field: _HybridModelSystem
		Type: ProjectM.Hybrid.HybridModelSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _SequencerEntityAssociationSystem
		Type: ProjectM.Sequencer.SequencerEntityAssociationSystem
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _AdditionalMaterialEntries
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/GameObjectMaterialChange>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _GameObjectsThisFrame
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/HybridRendererAndInstanceId>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _GameObjectsLastFrame
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/HybridRendererAndInstanceId>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _LastFrameState
		Type: System.Collections.Generic.Dictionary`2<ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/HybridRendererAndInstanceId,ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/GameObjectMaterialChange>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _HybridModelRendererVersionLastFrame
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _Renderers
		Type: System.Collections.Generic.List`1<UnityEngine.Renderer>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _CachedMaterialSetter_1
		Type: UnityEngine.Material[]
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _CachedMaterialSetter_2
		Type: UnityEngine.Material[]
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _ReplacedMaterialsForRenderer
		Type: System.Collections.Generic.Dictionary`2<System.Int32,ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/ReplacedMaterial>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _MaterialPool
		Type: ProjectM.Sequencer.MaterialPool
		Offset in Defining Type: 0x70
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x049559B0
		Ram Offset 0x1849565b0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04955CB0
		Ram Offset 0x1849568b0
		Virtual Method Slot: 9

	Method: AddAdditionalMaterial:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04955710
		Ram Offset 0x184956310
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
			Name: additionalFakeEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04955CD0
		Ram Offset 0x1849568d0
		Virtual Method Slot: 13

	Method: RestoreMaterialsForHybridModelRendererComponent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04956D50
		Ram Offset 0x184957950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: ProjectM.Sequencer.AdditionalMaterialSystem_Hybrid/HybridRendererAndInstanceId
			Default Value: 
	Method: RestoreMaterialsForRenderer:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04956F80
		Ram Offset 0x184957b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: instanceId
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
