Type: MagicaCloth.MagicaBoneSpring:
	Base Class: 
		MagicaCloth.BaseCloth

	Interfaces:

	Static Field: DATA_VERSION
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 5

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
		File Offset 0x01FB06F0
		Ram Offset 0x181fb12f0
		Virtual Method Slot: 4

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01FB0700
		Ram Offset 0x181fb1300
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
		File Offset 0x01FB2400
		Ram Offset 0x181fb3000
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
		File Offset 0x01FB04E0
		Ram Offset 0x181fb10e0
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
		File Offset 0x01FB1DE0
		Ram Offset 0x181fb29e0
		Virtual Method Slot: 53

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: UserTransformLocalPosition:
		Accessibility: Family
		Return Type: Unity.Mathematics.float3
		File Offset 0x01FB2420
		Ram Offset 0x181fb3020
		Virtual Method Slot: 54

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: UserTransformLocalRotation:
		Accessibility: Family
		Return Type: Unity.Mathematics.quaternion
		File Offset 0x01FB2510
		Ram Offset 0x181fb3110
		Virtual Method Slot: 55

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: IsRequiresDeformer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
		Virtual Method Slot: 56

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
		File Offset 0x01FB1E80
		Ram Offset 0x181fb2a80
		Virtual Method Slot: 34

	Method: GetTransformList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<UnityEngine.Transform>
		File Offset 0x01FB1AB0
		Ram Offset 0x181fb26b0
		Virtual Method Slot: 65535

	Method: GetUseTransform:
		Accessibility: Private
		Return Type: UnityEngine.Transform
		File Offset 0x01FB1DE0
		Ram Offset 0x181fb29e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: get_UseTransformCount:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x01FB2B20
		Ram Offset 0x181fb3720
		Virtual Method Slot: 65535

	Method: GetVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x000CAA90
		Ram Offset 0x1800cb690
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
		File Offset 0x01FB2620
		Ram Offset 0x181fb3220
		Virtual Method Slot: 37

	Method: GetInformation:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01FB0E70
		Ram Offset 0x181fb1a70
		Virtual Method Slot: 39

	Method: ReplaceBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FB1F90
		Ram Offset 0x181fb2b90
		Virtual Method Slot: 40

		Parameter 0:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 
	Method: GetEditorPositionNormalTangent:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01FB0920
		Ram Offset 0x181fb1520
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
		File Offset 0x01FB0D80
		Ram Offset 0x181fb1980
		Virtual Method Slot: 42

	Method: GetEditorLineList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x01FB0830
		Ram Offset 0x181fb1430
		Virtual Method Slot: 43

	Method: GetSelectionList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x01FB19E0
		Ram Offset 0x181fb25e0
		Virtual Method Slot: 44

	Method: GetUseList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x01FB1BE0
		Ram Offset 0x181fb27e0
		Virtual Method Slot: 45

	Method: GetAllShareDataObject:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<MagicaCloth.ShareDataObject>
		File Offset 0x01FB0680
		Ram Offset 0x181fb1280
		Virtual Method Slot: 31

	Method: DuplicateShareDataObject:
		Accessibility: Public
		Return Type: MagicaCloth.ShareDataObject
		File Offset 0x01FB0570
		Ram Offset 0x181fb1170
		Virtual Method Slot: 32

		Parameter 0:
			Name: source
			Type: MagicaCloth.ShareDataObject
			Default Value: 
	Method: ResetParams:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01FB20A0
		Ram Offset 0x181fb2ca0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01FB29B0
		Ram Offset 0x181fb35b0
		Virtual Method Slot: 65535
