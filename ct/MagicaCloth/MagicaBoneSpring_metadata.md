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
		File Offset 0x03B1CF40
		Ram Offset 0x183b1e140
		Virtual Method Slot: 4

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03B1CF50
		Ram Offset 0x183b1e150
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
		File Offset 0x03B1EC50
		Ram Offset 0x183b1fe50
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
		File Offset 0x03B1CD30
		Ram Offset 0x183b1df30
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
		File Offset 0x03B1E630
		Ram Offset 0x183b1f830
		Virtual Method Slot: 53

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: UserTransformLocalPosition:
		Accessibility: Family
		Return Type: Unity.Mathematics.float3
		File Offset 0x03B1EC70
		Ram Offset 0x183b1fe70
		Virtual Method Slot: 54

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: UserTransformLocalRotation:
		Accessibility: Family
		Return Type: Unity.Mathematics.quaternion
		File Offset 0x03B1ED60
		Ram Offset 0x183b1ff60
		Virtual Method Slot: 55

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: IsRequiresDeformer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C74F60
		Ram Offset 0x180c76160
		Virtual Method Slot: 56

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
		File Offset 0x03B1E6D0
		Ram Offset 0x183b1f8d0
		Virtual Method Slot: 34

	Method: GetTransformList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<UnityEngine.Transform>
		File Offset 0x03B1E300
		Ram Offset 0x183b1f500
		Virtual Method Slot: 65535

	Method: GetUseTransform:
		Accessibility: Private
		Return Type: UnityEngine.Transform
		File Offset 0x03B1E630
		Ram Offset 0x183b1f830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: get_UseTransformCount:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x03B1F370
		Ram Offset 0x183b20570
		Virtual Method Slot: 65535

	Method: GetVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D89FF0
		Ram Offset 0x180d8b1f0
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
		File Offset 0x03B1EE70
		Ram Offset 0x183b20070
		Virtual Method Slot: 37

	Method: GetInformation:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03B1D6C0
		Ram Offset 0x183b1e8c0
		Virtual Method Slot: 39

	Method: ReplaceBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B1E7E0
		Ram Offset 0x183b1f9e0
		Virtual Method Slot: 40

		Parameter 0:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 
	Method: GetEditorPositionNormalTangent:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03B1D170
		Ram Offset 0x183b1e370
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
		File Offset 0x03B1D5D0
		Ram Offset 0x183b1e7d0
		Virtual Method Slot: 42

	Method: GetEditorLineList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x03B1D080
		Ram Offset 0x183b1e280
		Virtual Method Slot: 43

	Method: GetSelectionList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x03B1E230
		Ram Offset 0x183b1f430
		Virtual Method Slot: 44

	Method: GetUseList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x03B1E430
		Ram Offset 0x183b1f630
		Virtual Method Slot: 45

	Method: GetAllShareDataObject:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<MagicaCloth.ShareDataObject>
		File Offset 0x03B1CED0
		Ram Offset 0x183b1e0d0
		Virtual Method Slot: 31

	Method: DuplicateShareDataObject:
		Accessibility: Public
		Return Type: MagicaCloth.ShareDataObject
		File Offset 0x03B1CDC0
		Ram Offset 0x183b1dfc0
		Virtual Method Slot: 32

		Parameter 0:
			Name: source
			Type: MagicaCloth.ShareDataObject
			Default Value: 
	Method: ResetParams:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03B1E8F0
		Ram Offset 0x183b1faf0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B1F200
		Ram Offset 0x183b20400
		Virtual Method Slot: 65535
