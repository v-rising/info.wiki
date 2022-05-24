Type: MagicaCloth.MagicaBoneCloth:
	Base Class: 
		MagicaCloth.BaseCloth

	Interfaces:

	Static Field: DATA_VERSION
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 6

	Static Field: ERR_DATA_VERSION
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 3

	Field: meshData
		Type: MagicaCloth.MeshData
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: meshDataHash
		Type: System.Int32
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: meshDataVersion
		Type: System.Int32
		Offset in Defining Type: 0xC4
		Has Default: False

	Field: clothTarget
		Type: MagicaCloth.BoneClothTarget
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: useTransformList
		Type: System.Collections.Generic.List`1<UnityEngine.Transform>
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: useTransformPositionList
		Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: useTransformRotationList
		Type: System.Collections.Generic.List`1<UnityEngine.Quaternion>
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: useTransformScaleList
		Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
		Offset in Defining Type: 0xE8
		Has Default: False

	Method: GetComponentType:
		Accessibility: Public
		Return Type: MagicaCloth.ComponentType
		File Offset 0x01FAD670
		Ram Offset 0x181fae270
		Virtual Method Slot: 4

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01FAD680
		Ram Offset 0x181fae280
		Virtual Method Slot: 18

	Method: get_ClothTarget:
		Accessibility: Public
		Return Type: MagicaCloth.BoneClothTarget
		File Offset 0x01531650
		Ram Offset 0x181532250
		Virtual Method Slot: 65535

	Method: get_MeshData:
		Accessibility: Public
		Return Type: MagicaCloth.MeshData
		File Offset 0x00CD07D0
		Ram Offset 0x180cd13d0
		Virtual Method Slot: 65535

	Method: Reset:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FAFD90
		Ram Offset 0x181fb0990
		Virtual Method Slot: 46

	Method: OnValidate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FAF930
		Ram Offset 0x181fb0530
		Virtual Method Slot: 47

	Method: ClothInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FAD470
		Ram Offset 0x181fae070
		Virtual Method Slot: 48

	Method: ClothDispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FAD430
		Ram Offset 0x181fae030
		Virtual Method Slot: 51

	Method: ClothActive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FAD420
		Ram Offset 0x181fae020
		Virtual Method Slot: 49

	Method: UserFlag:
		Accessibility: Family
		Return Type: System.UInt32
		File Offset 0x01FAFDB0
		Ram Offset 0x181fb09b0
		Virtual Method Slot: 52

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: UserTransform:
		Accessibility: Family
		Return Type: UnityEngine.Transform
		File Offset 0x01FAF780
		Ram Offset 0x181fb0380
		Virtual Method Slot: 53

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: UserTransformLocalPosition:
		Accessibility: Family
		Return Type: Unity.Mathematics.float3
		File Offset 0x01FAFDF0
		Ram Offset 0x181fb09f0
		Virtual Method Slot: 54

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: UserTransformLocalRotation:
		Accessibility: Family
		Return Type: Unity.Mathematics.quaternion
		File Offset 0x01FAFEE0
		Ram Offset 0x181fb0ae0
		Virtual Method Slot: 55

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: GetDeformer:
		Accessibility: Public
		Return Type: MagicaCloth.BaseMeshDeformer
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 57

	Method: GetMeshData:
		Accessibility: Family
		Return Type: MagicaCloth.MeshData
		File Offset 0x00CD07D0
		Ram Offset 0x180cd13d0
		Virtual Method Slot: 58

	Method: WorkerInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 59

	Method: IsRequiresDeformer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
		Virtual Method Slot: 56

	Method: SetDeformerUseVertex:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 60

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: deformer
			Type: MagicaCloth.BaseMeshDeformer
			Default Value: 
	Method: ChangeUseUnityPhysics:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FAD3D0
		Ram Offset 0x181fadfd0
		Virtual Method Slot: 30

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: OnChangeCalculation:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01FAF820
		Ram Offset 0x181fb0420
		Virtual Method Slot: 34

	Method: GetTransformList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<UnityEngine.Transform>
		File Offset 0x01FAF480
		Ram Offset 0x181fb0080
		Virtual Method Slot: 65535

	Method: GetUseTransform:
		Accessibility: Private
		Return Type: UnityEngine.Transform
		File Offset 0x01FAF780
		Ram Offset 0x181fb0380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: get_UseTransformCount:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x01FB04A0
		Ram Offset 0x181fb10a0
		Virtual Method Slot: 65535

	Method: GetVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x000CAB30
		Ram Offset 0x1800cb730
		Virtual Method Slot: 35

	Method: GetErrorVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x000CA7A0
		Ram Offset 0x1800cb3a0
		Virtual Method Slot: 36

	Method: CreateVerifyData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FAD4B0
		Ram Offset 0x181fae0b0
		Virtual Method Slot: 38

	Method: VerifyData:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x01FAFFF0
		Ram Offset 0x181fb0bf0
		Virtual Method Slot: 37

	Method: GetInformation:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01FADCE0
		Ram Offset 0x181fae8e0
		Virtual Method Slot: 39

	Method: ReplaceBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FAF940
		Ram Offset 0x181fb0540
		Virtual Method Slot: 40

		Parameter 0:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 
	Method: GetEditorPositionNormalTangent:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01FAD8A0
		Ram Offset 0x181fae4a0
		Virtual Method Slot: 41

		Parameter 0:
			Name: wposList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
		Parameter 1:
			Name: wnorList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
		Parameter 2:
			Name: wtanList
			Type: System.Collections.Generic.List`1<UnityEngine.Vector3>
			Default Value: 
	Method: GetEditorTriangleList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x01FADBF0
		Ram Offset 0x181fae7f0
		Virtual Method Slot: 42

	Method: GetEditorLineList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x01FAD7B0
		Ram Offset 0x181fae3b0
		Virtual Method Slot: 43

	Method: GetSelectionList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x01FAF3B0
		Ram Offset 0x181faffb0
		Virtual Method Slot: 44

	Method: GetUseList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 45

	Method: GetAllShareDataObject:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<MagicaCloth.ShareDataObject>
		File Offset 0x01FAD600
		Ram Offset 0x181fae200
		Virtual Method Slot: 31

	Method: DuplicateShareDataObject:
		Accessibility: Public
		Return Type: MagicaCloth.ShareDataObject
		File Offset 0x01FAD4F0
		Ram Offset 0x181fae0f0
		Virtual Method Slot: 32

		Parameter 0:
			Name: source
			Type: MagicaCloth.ShareDataObject
			Default Value: 
	Method: ResetParams:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FAFA50
		Ram Offset 0x181fb0650
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FB0330
		Ram Offset 0x181fb0f30
		Virtual Method Slot: 65535
