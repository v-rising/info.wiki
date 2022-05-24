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
		File Offset 0x03B19EC0
		Ram Offset 0x183b1b0c0
		Virtual Method Slot: 4

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03B19ED0
		Ram Offset 0x183b1b0d0
		Virtual Method Slot: 18

	Method: get_ClothTarget:
		Accessibility: Public
		Return Type: MagicaCloth.BoneClothTarget
		File Offset 0x00C87A20
		Ram Offset 0x180c88c20
		Virtual Method Slot: 65535

	Method: get_MeshData:
		Accessibility: Public
		Return Type: MagicaCloth.MeshData
		File Offset 0x00C71EF0
		Ram Offset 0x180c730f0
		Virtual Method Slot: 65535

	Method: Reset:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B1C5E0
		Ram Offset 0x183b1d7e0
		Virtual Method Slot: 46

	Method: OnValidate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B1C180
		Ram Offset 0x183b1d380
		Virtual Method Slot: 47

	Method: ClothInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B19CC0
		Ram Offset 0x183b1aec0
		Virtual Method Slot: 48

	Method: ClothDispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B19C80
		Ram Offset 0x183b1ae80
		Virtual Method Slot: 51

	Method: ClothActive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B19C70
		Ram Offset 0x183b1ae70
		Virtual Method Slot: 49

	Method: UserFlag:
		Accessibility: Family
		Return Type: System.UInt32
		File Offset 0x03B1C600
		Ram Offset 0x183b1d800
		Virtual Method Slot: 52

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: UserTransform:
		Accessibility: Family
		Return Type: UnityEngine.Transform
		File Offset 0x03B1BFD0
		Ram Offset 0x183b1d1d0
		Virtual Method Slot: 53

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: UserTransformLocalPosition:
		Accessibility: Family
		Return Type: Unity.Mathematics.float3
		File Offset 0x03B1C640
		Ram Offset 0x183b1d840
		Virtual Method Slot: 54

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: UserTransformLocalRotation:
		Accessibility: Family
		Return Type: Unity.Mathematics.quaternion
		File Offset 0x03B1C730
		Ram Offset 0x183b1d930
		Virtual Method Slot: 55

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: GetDeformer:
		Accessibility: Public
		Return Type: MagicaCloth.BaseMeshDeformer
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 57

	Method: GetMeshData:
		Accessibility: Family
		Return Type: MagicaCloth.MeshData
		File Offset 0x00C71EF0
		Ram Offset 0x180c730f0
		Virtual Method Slot: 58

	Method: WorkerInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 59

	Method: IsRequiresDeformer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C74F60
		Ram Offset 0x180c76160
		Virtual Method Slot: 56

	Method: SetDeformerUseVertex:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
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
		File Offset 0x03B19C20
		Ram Offset 0x183b1ae20
		Virtual Method Slot: 30

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: OnChangeCalculation:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B1C070
		Ram Offset 0x183b1d270
		Virtual Method Slot: 34

	Method: GetTransformList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<UnityEngine.Transform>
		File Offset 0x03B1BCD0
		Ram Offset 0x183b1ced0
		Virtual Method Slot: 65535

	Method: GetUseTransform:
		Accessibility: Private
		Return Type: UnityEngine.Transform
		File Offset 0x03B1BFD0
		Ram Offset 0x183b1d1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: get_UseTransformCount:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x03B1CCF0
		Ram Offset 0x183b1def0
		Virtual Method Slot: 65535

	Method: GetVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00CA7930
		Ram Offset 0x180ca8b30
		Virtual Method Slot: 35

	Method: GetErrorVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00CA7920
		Ram Offset 0x180ca8b20
		Virtual Method Slot: 36

	Method: CreateVerifyData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B19D00
		Ram Offset 0x183b1af00
		Virtual Method Slot: 38

	Method: VerifyData:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x03B1C840
		Ram Offset 0x183b1da40
		Virtual Method Slot: 37

	Method: GetInformation:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03B1A530
		Ram Offset 0x183b1b730
		Virtual Method Slot: 39

	Method: ReplaceBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B1C190
		Ram Offset 0x183b1d390
		Virtual Method Slot: 40

		Parameter 0:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 
	Method: GetEditorPositionNormalTangent:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03B1A0F0
		Ram Offset 0x183b1b2f0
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
		File Offset 0x03B1A440
		Ram Offset 0x183b1b640
		Virtual Method Slot: 42

	Method: GetEditorLineList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x03B1A000
		Ram Offset 0x183b1b200
		Virtual Method Slot: 43

	Method: GetSelectionList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x03B1BC00
		Ram Offset 0x183b1ce00
		Virtual Method Slot: 44

	Method: GetUseList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 45

	Method: GetAllShareDataObject:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<MagicaCloth.ShareDataObject>
		File Offset 0x03B19E50
		Ram Offset 0x183b1b050
		Virtual Method Slot: 31

	Method: DuplicateShareDataObject:
		Accessibility: Public
		Return Type: MagicaCloth.ShareDataObject
		File Offset 0x03B19D40
		Ram Offset 0x183b1af40
		Virtual Method Slot: 32

		Parameter 0:
			Name: source
			Type: MagicaCloth.ShareDataObject
			Default Value: 
	Method: ResetParams:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03B1C2A0
		Ram Offset 0x183b1d4a0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B1CB80
		Ram Offset 0x183b1dd80
		Virtual Method Slot: 65535
