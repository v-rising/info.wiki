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
		File Offset 0x01FA7B20
		Ram Offset 0x181fa8d20
		Virtual Method Slot: 65535

	Method: RefreshCustomizationColors:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA8070
		Ram Offset 0x181fa9270
		Virtual Method Slot: 65535

	Method: SetHairColor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA8B60
		Ram Offset 0x181fa9d60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: SetSkinColor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA8C40
		Ram Offset 0x181fa9e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: SetEyeColor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA8A80
		Ram Offset 0x181fa9c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: AddAttachment:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FA6300
		Ram Offset 0x181fa7500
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
		File Offset 0x01FA85E0
		Ram Offset 0x181fa97e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: attachmentKey
			Type: ProjectM.AttachmentKey
			Default Value: 
	Method: HasAttachmentOfType:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01FA7F90
		Ram Offset 0x181fa9190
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
		File Offset 0x01FA89D0
		Ram Offset 0x181fa9bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: customizationCategory
			Type: ProjectM.CustomizationCategoryEnum
			Default Value: 
	Method: RemoveAttachmentAtIndex:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FA82B0
		Ram Offset 0x181fa94b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: TryFindBone:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01FA8D20
		Ram Offset 0x181fa9f20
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
		File Offset 0x01FA79E0
		Ram Offset 0x181fa8be0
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
		File Offset 0x01FA8F60
		Ram Offset 0x181faa160
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FA8E80
		Ram Offset 0x181faa080
		Virtual Method Slot: 65535

	Method: <AddAttachment>g__SetColliders|36_0:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x01FA8DB0
		Ram Offset 0x181fa9fb0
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