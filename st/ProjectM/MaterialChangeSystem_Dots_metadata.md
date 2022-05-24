Type: ProjectM.Sequencer.MaterialChangeSystem_Dots:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.MaterialChangeSystem_Dots/OriginalMaterial
		ProjectM.Sequencer.MaterialChangeSystem_Dots/EntityMaterialChange

	Field: _EntityMaterialChanges
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Dots/EntityMaterialChange>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _LastFrameChanges
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Dots/EntityMaterialChange>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _Entity_OriginalMaterials
		Type: System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,System.Collections.Generic.List`1<ProjectM.Sequencer.MaterialChangeSystem_Dots/OriginalMaterial>>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _CopiedMaterials
		Type: System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,UnityEngine.Material>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _MaterialPool
		Type: ProjectM.Sequencer.MaterialPool
		Offset in Defining Type: 0x38
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04C28CC0
		Ram Offset 0x184c298c0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04C28E20
		Ram Offset 0x184c29a20
		Virtual Method Slot: 9

	Method: AddMaterialChange:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04C28A80
		Ram Offset 0x184c29680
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
		File Offset 0x04C29070
		Ram Offset 0x184c29c70
		Virtual Method Slot: 13

	Method: RestoreMaterials:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04C299E0
		Ram Offset 0x184c2a5e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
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
