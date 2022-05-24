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
		File Offset 0x03B17C00
		Ram Offset 0x183b18e00
		Virtual Method Slot: 5

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 6

	Method: Active:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 7

	Method: Inactive:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 8

	Method: get_AvatarPartsCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03B18A40
		Ram Offset 0x183b19c40
		Virtual Method Slot: 65535

	Method: GetAvatarParts:
		Accessibility: Public
		Return Type: MagicaCloth.MagicaAvatarParts
		File Offset 0x03B17C90
		Ram Offset 0x183b18e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: CreateBoneDict:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03B179A0
		Ram Offset 0x183b18ba0
		Virtual Method Slot: 65535

	Method: CreateColliderList:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03B17B80
		Ram Offset 0x183b18d80
		Virtual Method Slot: 65535

	Method: GetColliderCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03B17CF0
		Ram Offset 0x183b18ef0
		Virtual Method Slot: 65535

	Method: CheckOverlappingTransform:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<UnityEngine.Transform>
		File Offset 0x03B17790
		Ram Offset 0x183b18990
		Virtual Method Slot: 65535

	Method: AddAvatarParts:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03B16660
		Ram Offset 0x183b17860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parts
			Type: MagicaCloth.MagicaAvatarParts
			Default Value: 
	Method: AddBone:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03B17470
		Ram Offset 0x183b18670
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
		File Offset 0x03B187D0
		Ram Offset 0x183b199d0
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
		File Offset 0x03B187A0
		Ram Offset 0x183b199a0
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
		File Offset 0x03B17E60
		Ram Offset 0x183b19060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parts
			Type: MagicaCloth.MagicaAvatarParts
			Default Value: 
	Method: RemoveAvatarParts:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B17D60
		Ram Offset 0x183b18f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: partsId
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B188F0
		Ram Offset 0x183b19af0
		Virtual Method Slot: 65535
