Type: ProjectM.HybridEquipmentUser:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.Hybrid.IHybridComponent

	Nested Types:
		ProjectM.HybridEquipmentUser/BoneMapping
		ProjectM.HybridEquipmentUser/AttachedInstances
		ProjectM.HybridEquipmentUser/<>c__DisplayClass36_0

	Static Field: _ColliderComponents
		Type: System.Collections.Generic.List`1<MagicaCloth.ColliderComponent>
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: _TransformComponents
		Type: System.Collections.Generic.List`1<UnityEngine.Transform>
		Offset in Defining Type: 0x8
		Has Default: False

	Field: RootBone
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x18
		Has Default: False

	Field: FemaleVampire
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: CloakBottom
		Type: UnityEngine.SkinnedMeshRenderer
		Offset in Defining Type: 0x28
		Has Default: False

	Field: HairCollection
		Type: ProjectM.FeaturesCollection
		Offset in Defining Type: 0x30
		Has Default: False

	Field: FaceCollection
		Type: ProjectM.FeaturesCollection
		Offset in Defining Type: 0x38
		Has Default: False

	Field: FeatureCollection
		Type: ProjectM.FeaturesCollection
		Offset in Defining Type: 0x40
		Has Default: False

	Field: AccessoryCollection
		Type: ProjectM.FeaturesCollection
		Offset in Defining Type: 0x48
		Has Default: False

	Field: HairColorCollection
		Type: ProjectM.ColorCollection
		Offset in Defining Type: 0x50
		Has Default: False

	Field: SkinColorCollection
		Type: ProjectM.ColorCollection
		Offset in Defining Type: 0x58
		Has Default: False

	Field: EyeColorCollection
		Type: ProjectM.ColorCollection
		Offset in Defining Type: 0x60
		Has Default: False

	Field: HeadColliders
		Type: MagicaCloth.ColliderComponent[]
		Offset in Defining Type: 0x68
		Has Default: False

	Field: NeckColliders
		Type: MagicaCloth.ColliderComponent[]
		Offset in Defining Type: 0x70
		Has Default: False

	Field: ChestColliders
		Type: MagicaCloth.ColliderComponent[]
		Offset in Defining Type: 0x78
		Has Default: False

	Field: GutColliders
		Type: MagicaCloth.ColliderComponent[]
		Offset in Defining Type: 0x80
		Has Default: False

	Field: PelvisColliders
		Type: MagicaCloth.ColliderComponent[]
		Offset in Defining Type: 0x88
		Has Default: False

	Field: LeftLegColliders
		Type: MagicaCloth.ColliderComponent[]
		Offset in Defining Type: 0x90
		Has Default: False

	Field: RightLegColliders
		Type: MagicaCloth.ColliderComponent[]
		Offset in Defining Type: 0x98
		Has Default: False

	Field: LeftArmColliders
		Type: MagicaCloth.ColliderComponent[]
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: RightArmColliders
		Type: MagicaCloth.ColliderComponent[]
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: MountColliders
		Type: MagicaCloth.ColliderComponent[]
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: CloakColliders
		Type: MagicaCloth.ColliderComponent[]
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: _BonesMappings
		Type: ProjectM.HybridEquipmentUser/BoneMapping[]
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: _HybridModelRendererComponent
		Type: ProjectM.Hybrid.HybridModelRendererComponent
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: _HybridModelBonesComponent
		Type: ProjectM.Hybrid.HybridModelBonesComponent
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: _HybridModelAnimationComponent
		Type: ProjectM.Hybrid.HybridModelAnimationComponent
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: _CurrentAttached
		Type: ProjectM.StructList`1<ProjectM.HybridEquipmentUser/AttachedInstances>
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: _CustomizationColors
		Type: ProjectM.Hybrid.CustomizationColors
		Offset in Defining Type: 0xE8
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0487C420
		Ram Offset 0x18487d020
		Virtual Method Slot: 65535

	Method: RefreshCustomizationColors:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0487C970
		Ram Offset 0x18487d570
		Virtual Method Slot: 65535

	Method: SetHairColor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0487D460
		Ram Offset 0x18487e060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: SetSkinColor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0487D540
		Ram Offset 0x18487e140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: SetEyeColor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0487D380
		Ram Offset 0x18487df80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: AddAttachment:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0487AC00
		Ram Offset 0x18487b800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: attachmentKey
			Type: ProjectM.AttachmentKey
			Default Value: 
		Parameter 1:
			Name: prefab
			Type: ProjectM.Hybrid.HybridEquipmentComponent
			Default Value: 
		Parameter 2:
			Name: isLocalPlayer
			Type: System.Boolean
			Default Value: 
	Method: RemoveAttachment:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0487CEE0
		Ram Offset 0x18487dae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: attachmentKey
			Type: ProjectM.AttachmentKey
			Default Value: 
	Method: HasAttachmentOfType:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0487C890
		Ram Offset 0x18487d490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: customizationCategory
			Type: ProjectM.CustomizationCategoryEnum
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: RemoveAttachmentsOfType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0487D2D0
		Ram Offset 0x18487ded0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: customizationCategory
			Type: ProjectM.CustomizationCategoryEnum
			Default Value: 
	Method: RemoveAttachmentAtIndex:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0487CBB0
		Ram Offset 0x18487d7b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: TryFindBone:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0487D620
		Ram Offset 0x18487e220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: skeletonBones
			Type: ProjectM.HybridEquipmentUser/BoneMapping[]
			Default Value: 
		Parameter 1:
			Name: boneName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: AddComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0487C2E0
		Ram Offset 0x18487cee0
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
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0487D860
		Ram Offset 0x18487e460
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0487D780
		Ram Offset 0x18487e380
		Virtual Method Slot: 65535

	Method: <AddAttachment>g__SetColliders|36_0:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x0487D6B0
		Ram Offset 0x18487e2b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: con
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: colliders
			Type: MagicaCloth.ColliderComponent[][]
			Default Value: 
		Parameter 2:
			Name: 
			Type: ProjectM.HybridEquipmentUser/<>c__DisplayClass36_0
			Default Value: 