Type: ProjectM.Hybrid.HybridModelRendererComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.Hybrid.IHybridComponent

	Nested Types:
		ProjectM.Hybrid.HybridModelRendererComponent/RendererAndTag
		ProjectM.Hybrid.HybridModelRendererComponent/OriginalMaterial

	Static Field: _RendererAndTag
		Type: System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent/RendererAndTag>
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: _Block
		Type: UnityEngine.MaterialPropertyBlock
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: BaseColor
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: EmissiveColor
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False

	Field: DefaultRendererTag
		Type: ProjectM.RendererTagAsset
		Offset in Defining Type: 0x18
		Has Default: False

	Static Field: SkinColor
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Static Field: HairColor
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: <RendererChangeVersion>k__BackingField
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Static Field: EyeColor
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Static Field: ExtraColor
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: _NestedRenderers
		Type: System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _RendererEnabledState
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Masks
		Type: System.Int32[]
		Offset in Defining Type: 0x38
		Has Default: False

	Field: OriginalMaterials
		Type: ProjectM.Hybrid.HybridModelRendererComponent/OriginalMaterial[]
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Renderers
		Type: UnityEngine.Renderer[]
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _CustomizationTags
		Type: ProjectM.Hybrid.HybridRendererCustomizationTagEnum[]
		Offset in Defining Type: 0x50
		Has Default: False

	Field: CustomizationColors
		Type: ProjectM.Hybrid.CustomizationColors
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _NPCCustomizationTags
		Type: ProjectM.Hybrid.HybridRendererNPCCustomizationTagEnum[]
		Offset in Defining Type: 0x60
		Has Default: False

	Field: NPCCustomizationColors
		Type: ProjectM.Hybrid.NPCCustomizationColors
		Offset in Defining Type: 0x68
		Has Default: False

	Method: get_RendererChangeVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D29A80
		Ram Offset 0x180d2ac80
		Virtual Method Slot: 65535

	Method: set_RendererChangeVersion:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D7A390
		Ram Offset 0x180d7b590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033C7C30
		Ram Offset 0x1833c8e30
		Virtual Method Slot: 65535

	Method: SetRendererEnabledState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033C9820
		Ram Offset 0x1833caa20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: RestoreMaterial:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033C9360
		Ram Offset 0x1833ca560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderer
			Type: UnityEngine.Renderer
			Default Value: 
	Method: SetOriginalMaterialForRendererNotNested:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033C96F0
		Ram Offset 0x1833ca8f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderer
			Type: UnityEngine.Renderer
			Default Value: 
		Parameter 1:
			Name: material
			Type: UnityEngine.Material
			Default Value: 
	Method: RestoreMaterialInternal:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033C90D0
		Ram Offset 0x1833ca2d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderer
			Type: UnityEngine.Renderer
			Default Value: 
		Parameter 1:
			Name: foundRenderer
			Type: System.Boolean
			Default Value: 
	Method: AddOtherPropertiesToBlock:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033C7B30
		Ram Offset 0x1833c8d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderer
			Type: UnityEngine.Renderer
			Default Value: 
		Parameter 1:
			Name: block
			Type: UnityEngine.MaterialPropertyBlock
			Default Value: 
	Method: UpdateCustomizationColors:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033C9A30
		Ram Offset 0x1833cac30
		Virtual Method Slot: 65535

	Method: SetCustomizationColorToBlock:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033C9380
		Ram Offset 0x1833ca580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: customizationTags
			Type: ProjectM.Hybrid.HybridRendererCustomizationTagEnum
			Default Value: 
		Parameter 1:
			Name: block
			Type: UnityEngine.MaterialPropertyBlock
			Default Value: 
	Method: AddOtherNPCPropertiesToBlock:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033C7A30
		Ram Offset 0x1833c8c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderer
			Type: UnityEngine.Renderer
			Default Value: 
		Parameter 1:
			Name: block
			Type: UnityEngine.MaterialPropertyBlock
			Default Value: 
	Method: UpdateNPCCustomizationColors:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033C9D20
		Ram Offset 0x1833caf20
		Virtual Method Slot: 65535

	Method: SetNPCCustomizationColorToBlock:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033C9500
		Ram Offset 0x1833ca700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: customizationTags
			Type: ProjectM.Hybrid.HybridRendererNPCCustomizationTagEnum
			Default Value: 
		Parameter 1:
			Name: block
			Type: UnityEngine.MaterialPropertyBlock
			Default Value: 
	Method: AddHybridRenderer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033C79C0
		Ram Offset 0x1833c8bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hybridRenderer
			Type: ProjectM.Hybrid.HybridModelRendererComponent
			Default Value: 
	Method: RemoveHybridRenderer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033C8F60
		Ram Offset 0x1833ca160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hybridRenderer
			Type: ProjectM.Hybrid.HybridModelRendererComponent
			Default Value: 
	Method: GetOriginalMaterialForRenderer:
		Accessibility: Public
		Return Type: UnityEngine.Material
		File Offset 0x033C8820
		Ram Offset 0x1833c9a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderer
			Type: UnityEngine.Renderer
			Default Value: 
	Method: GetAllRenderers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033C8600
		Ram Offset 0x1833c9800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderers
			Type: System.Collections.Generic.List`1<UnityEngine.Renderer>
			Default Value: 
	Method: GetAllMasks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033C8400
		Ram Offset 0x1833c9600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: masks
			Type: System.Collections.Generic.List`1<System.Int32>
			Default Value: 
	Method: GetRenderersWithMask:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033C8CF0
		Ram Offset 0x1833c9ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderers
			Type: System.Collections.Generic.List`1<UnityEngine.Renderer>
			Default Value: 
		Parameter 1:
			Name: rendererTagMask
			Type: System.Int32
			Default Value: 
	Method: RendererExists:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x033C8FC0
		Ram Offset 0x1833ca1c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderer
			Type: UnityEngine.Renderer
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetRenderTags:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033C8AF0
		Ram Offset 0x1833c9cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderers
			Type: System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent/RendererAndTag>
			Default Value: 
	Method: GetRendererAndTags:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033C8B70
		Ram Offset 0x1833c9d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: currentTag
			Type: ProjectM.RendererTagAsset
			Default Value: 
		Parameter 2:
			Name: renderers
			Type: System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent/RendererAndTag>
			Default Value: 
	Method: AddComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA60C0
		Ram Offset 0x181fa72c0
		Virtual Method Slot: 4

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: hybridEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: Test:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject>
			Default Value: 
		Parameter 1:
			Name: outIssues
			Type: System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033CA190
		Ram Offset 0x1833cb390
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033CA010
		Ram Offset 0x1833cb210
		Virtual Method Slot: 65535
