Type: MagicaCloth.MagicaMeshCloth:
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

	Field: virtualDeformer
		Type: MagicaCloth.MagicaVirtualDeformer
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: virtualDeformerHash
		Type: System.Int32
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: virtualDeformerVersion
		Type: System.Int32
		Offset in Defining Type: 0xC4
		Has Default: False

	Method: GetComponentType:
		Accessibility: Public
		Return Type: MagicaCloth.ComponentType
		File Offset 0x03B20AA0
		Ram Offset 0x183b21ca0
		Virtual Method Slot: 4

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03B20AB0
		Ram Offset 0x183b21cb0
		Virtual Method Slot: 18

	Method: get_Deformer:
		Accessibility: Public
		Return Type: MagicaCloth.VirtualMeshDeformer
		File Offset 0x03B22D00
		Ram Offset 0x183b23f00
		Virtual Method Slot: 65535

	Method: Reset:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B22810
		Ram Offset 0x183b23a10
		Virtual Method Slot: 46

	Method: OnValidate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B1C180
		Ram Offset 0x183b1d380
		Virtual Method Slot: 47

	Method: OnInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B224C0
		Ram Offset 0x183b236c0
		Virtual Method Slot: 23

	Method: OnActive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B22490
		Ram Offset 0x183b23690
		Virtual Method Slot: 26

	Method: OnInactive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B224B0
		Ram Offset 0x183b236b0
		Virtual Method Slot: 27

	Method: OnDispose:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B224A0
		Ram Offset 0x183b236a0
		Virtual Method Slot: 24

	Method: UserFlag:
		Accessibility: Family
		Return Type: System.UInt32
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 52

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: UserTransform:
		Accessibility: Family
		Return Type: UnityEngine.Transform
		File Offset 0x00C796F0
		Ram Offset 0x180c7a8f0
		Virtual Method Slot: 53

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: UserTransformLocalPosition:
		Accessibility: Family
		Return Type: Unity.Mathematics.float3
		File Offset 0x03B22940
		Ram Offset 0x183b23b40
		Virtual Method Slot: 54

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: UserTransformLocalRotation:
		Accessibility: Family
		Return Type: Unity.Mathematics.quaternion
		File Offset 0x03B22970
		Ram Offset 0x183b23b70
		Virtual Method Slot: 55

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
	Method: IsRequiresDeformer:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C83970
		Ram Offset 0x180c84b70
		Virtual Method Slot: 56

	Method: GetDeformer:
		Accessibility: Public
		Return Type: MagicaCloth.BaseMeshDeformer
		File Offset 0x03B20B00
		Ram Offset 0x183b21d00
		Virtual Method Slot: 57

	Method: GetMeshData:
		Accessibility: Family
		Return Type: MagicaCloth.MeshData
		File Offset 0x03B21F30
		Ram Offset 0x183b23130
		Virtual Method Slot: 58

	Method: WorkerInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B22B20
		Ram Offset 0x183b23d20
		Virtual Method Slot: 59

	Method: SetDeformerUseVertex:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03B22830
		Ram Offset 0x183b23a30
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
		File Offset 0x03B20780
		Ram Offset 0x183b21980
		Virtual Method Slot: 30

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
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
		File Offset 0x03B229E0
		Ram Offset 0x183b23be0
		Virtual Method Slot: 37

	Method: GetInformation:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03B20BD0
		Ram Offset 0x183b21dd0
		Virtual Method Slot: 39

	Method: IsValidPointSelect:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03B223C0
		Ram Offset 0x183b235c0
		Virtual Method Slot: 65535

	Method: GetEditorPositionNormalTangent:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03B20B40
		Ram Offset 0x183b21d40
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
		File Offset 0x03B20BA0
		Ram Offset 0x183b21da0
		Virtual Method Slot: 42

	Method: GetEditorLineList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x03B20B10
		Ram Offset 0x183b21d10
		Virtual Method Slot: 43

	Method: GetSelectionList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x03B21F60
		Ram Offset 0x183b23160
		Virtual Method Slot: 44

	Method: GetUseList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x03B22150
		Ram Offset 0x183b23350
		Virtual Method Slot: 45

	Method: GetAllShareDataObject:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<MagicaCloth.ShareDataObject>
		File Offset 0x03B20A00
		Ram Offset 0x183b21c00
		Virtual Method Slot: 31

	Method: DuplicateShareDataObject:
		Accessibility: Public
		Return Type: MagicaCloth.ShareDataObject
		File Offset 0x03B20860
		Ram Offset 0x183b21a60
		Virtual Method Slot: 32

		Parameter 0:
			Name: source
			Type: MagicaCloth.ShareDataObject
			Default Value: 
	Method: ResetParams:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03B224D0
		Ram Offset 0x183b236d0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03B22CF0
		Ram Offset 0x183b23ef0
		Virtual Method Slot: 65535
