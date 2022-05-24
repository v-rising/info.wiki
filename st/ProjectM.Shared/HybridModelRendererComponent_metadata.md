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
		File Offset 0x004BFA40
		Ram Offset 0x1804c0640
		Virtual Method Slot: 65535

	Method: set_RendererChangeVersion:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D7E250
		Ram Offset 0x180d7ee50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x018A13D0
		Ram Offset 0x1818a1fd0
		Virtual Method Slot: 65535

	Method: SetRendererEnabledState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018A2FC0
		Ram Offset 0x1818a3bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: RestoreMaterial:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018A2B00
		Ram Offset 0x1818a3700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderer
			Type: UnityEngine.Renderer
			Default Value: 
	Method: SetOriginalMaterialForRendererNotNested:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018A2E90
		Ram Offset 0x1818a3a90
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
		File Offset 0x018A2870
		Ram Offset 0x1818a3470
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
		File Offset 0x018A12D0
		Ram Offset 0x1818a1ed0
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
		File Offset 0x018A31D0
		Ram Offset 0x1818a3dd0
		Virtual Method Slot: 65535

	Method: SetCustomizationColorToBlock:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x018A2B20
		Ram Offset 0x1818a3720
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
		File Offset 0x018A11D0
		Ram Offset 0x1818a1dd0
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
		File Offset 0x018A34C0
		Ram Offset 0x1818a40c0
		Virtual Method Slot: 65535

	Method: SetNPCCustomizationColorToBlock:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x018A2CA0
		Ram Offset 0x1818a38a0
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
		File Offset 0x018A1160
		Ram Offset 0x1818a1d60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hybridRenderer
			Type: ProjectM.Hybrid.HybridModelRendererComponent
			Default Value: 
	Method: RemoveHybridRenderer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018A2700
		Ram Offset 0x1818a3300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hybridRenderer
			Type: ProjectM.Hybrid.HybridModelRendererComponent
			Default Value: 
	Method: GetOriginalMaterialForRenderer:
		Accessibility: Public
		Return Type: UnityEngine.Material
		File Offset 0x018A1FC0
		Ram Offset 0x1818a2bc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderer
			Type: UnityEngine.Renderer
			Default Value: 
	Method: GetAllRenderers:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018A1DA0
		Ram Offset 0x1818a29a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderers
			Type: System.Collections.Generic.List`1<UnityEngine.Renderer>
			Default Value: 
	Method: GetAllMasks:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018A1BA0
		Ram Offset 0x1818a27a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: masks
			Type: System.Collections.Generic.List`1<System.Int32>
			Default Value: 
	Method: GetRenderersWithMask:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018A2490
		Ram Offset 0x1818a3090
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
		File Offset 0x018A2760
		Ram Offset 0x1818a3360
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
		File Offset 0x018A2290
		Ram Offset 0x1818a2e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: renderers
			Type: System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelRendererComponent/RendererAndTag>
			Default Value: 
	Method: GetRendererAndTags:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x018A2310
		Ram Offset 0x1818a2f10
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
		File Offset 0x018A1100
		Ram Offset 0x1818a1d00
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
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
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
		File Offset 0x018A3930
		Ram Offset 0x1818a4530
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x018A37B0
		Ram Offset 0x1818a43b0
		Virtual Method Slot: 65535
