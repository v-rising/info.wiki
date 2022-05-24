Type: MagicaCloth.MagicaAvatarRuntime:
	Base Class: 
		MagicaCloth.MagicaAvatarAccess

	Interfaces:

	Nested Types:
		MagicaCloth.MagicaAvatarRuntime/<>c__DisplayClass20_0

	Field: boneDict
		Type: System.Collections.Generic.Dictionary`2<System.String,UnityEngine.Transform>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: boneReferenceDict
		Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform,System.Int32>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: avatarPartsList
		Type: System.Collections.Generic.List`1<MagicaCloth.MagicaAvatarParts>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: colliderList
		Type: System.Collections.Generic.List`1<MagicaCloth.ColliderComponent>
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FAB390
		Ram Offset 0x181fabf90
		Virtual Method Slot: 5

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 6

	Method: Active:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 7

	Method: Inactive:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 8

	Method: get_AvatarPartsCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01FAC1D0
		Ram Offset 0x181facdd0
		Virtual Method Slot: 65535

	Method: GetAvatarParts:
		Accessibility: Public
		Return Type: MagicaCloth.MagicaAvatarParts
		File Offset 0x01FAB420
		Ram Offset 0x181fac020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: CreateBoneDict:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FAB130
		Ram Offset 0x181fabd30
		Virtual Method Slot: 65535

	Method: CreateColliderList:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FAB310
		Ram Offset 0x181fabf10
		Virtual Method Slot: 65535

	Method: GetColliderCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01FAB480
		Ram Offset 0x181fac080
		Virtual Method Slot: 65535

	Method: CheckOverlappingTransform:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<UnityEngine.Transform>
		File Offset 0x01FAAF20
		Ram Offset 0x181fabb20
		Virtual Method Slot: 65535

	Method: AddAvatarParts:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01FA9DF0
		Ram Offset 0x181faa9f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parts
			Type: MagicaCloth.MagicaAvatarParts
			Default Value: 
	Method: AddBone:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FAAC00
		Ram Offset 0x181fab800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: root
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: croot
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 2:
			Name: bone
			Type: UnityEngine.Transform
			Default Value: 
	Method: ReplaceSkinMeshRenderer:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FABF60
		Ram Offset 0x181facb60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: skinRenderer
			Type: UnityEngine.SkinnedMeshRenderer
			Default Value: 
		Parameter 1:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 
	Method: ReplaceMagicaComponent:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FABF30
		Ram Offset 0x181facb30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: comp
			Type: MagicaCloth.CoreComponent
			Default Value: 
		Parameter 1:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 
	Method: RemoveAvatarParts:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FAB5F0
		Ram Offset 0x181fac1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parts
			Type: MagicaCloth.MagicaAvatarParts
			Default Value: 
	Method: RemoveAvatarParts:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FAB4F0
		Ram Offset 0x181fac0f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: partsId
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FAC080
		Ram Offset 0x181facc80
		Virtual Method Slot: 65535
