Type: ProjectM.Sequencer.AdditionalMaterialSystem_Dots:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Sequencer.AdditionalMaterialSystem_Dots/AdditionMaterialEntry
		ProjectM.Sequencer.AdditionalMaterialSystem_Dots/CopiedEntity
		ProjectM.Sequencer.AdditionalMaterialSystem_Dots/AdditionalRenderer

	Static Field: BlinkColor
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: AlphaMultiply
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Static Field: DitherAlpha
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: RustleForceVector
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Static Field: RustleAnimationTime
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: OverlappingAnimationTime
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False

	Field: _SequencerEntityAssociationSystem
		Type: ProjectM.Sequencer.SequencerEntityAssociationSystem
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Archetype
		Type: Unity.Entities.EntityArchetype
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _AdditionMaterialEntries
		Type: System.Collections.Generic.List`1<ProjectM.Sequencer.AdditionalMaterialSystem_Dots/AdditionMaterialEntry>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _EntitiesThisFrame
		Type: System.Collections.Generic.List`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _EntitiesLastFrame
		Type: System.Collections.Generic.List`1<Unity.Entities.Entity>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _AdditionalRenderers
		Type: System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,ProjectM.Sequencer.AdditionalMaterialSystem_Dots/AdditionalRenderer>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _CopiedMaterials
		Type: System.Collections.Generic.Dictionary`2<Unity.Entities.Entity,System.Collections.Generic.List`1<UnityEngine.Material>>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _MaterialPool
		Type: ProjectM.Sequencer.MaterialPool
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04952CB0
		Ram Offset 0x1849538b0
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04953280
		Ram Offset 0x184953e80
		Virtual Method Slot: 9

	Method: AddAdditionalMaterial:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04952B00
		Ram Offset 0x184953700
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
			Name: importance
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: copyNormalMap
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: copyBaseMap
			Type: System.Boolean
			Default Value: 
		Parameter 5:
			Name: shadowCastingMode
			Type: UnityEngine.Rendering.ShadowCastingMode
			Default Value: 
		Parameter 6:
			Name: additionalFakeEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04953510
		Ram Offset 0x184954110
		Virtual Method Slot: 13

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x049555E0
		Ram Offset 0x1849561e0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
