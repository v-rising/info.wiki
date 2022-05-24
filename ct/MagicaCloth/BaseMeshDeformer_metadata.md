Type: MagicaCloth.BaseMeshDeformer:
	Base Class: 
		System.Object

	Interfaces:
		MagicaCloth.IEditorMesh
		MagicaCloth.IDataVerify
		MagicaCloth.IDataHash

	Field: meshData
		Type: MagicaCloth.MeshData
		Offset in Defining Type: 0x10
		Has Default: False

	Field: targetObject
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x18
		Has Default: False

	Field: dataHash
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: dataVersion
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: status
		Type: MagicaCloth.RuntimeStatus
		Offset in Defining Type: 0x28
		Has Default: False

	Field: parent
		Type: MagicaCloth.CoreComponent
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <MeshIndex>k__BackingField
		Type: System.Int32
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <VertexCount>k__BackingField
		Type: System.Int32
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: <SkinningVertexCount>k__BackingField
		Type: System.Int32
		Offset in Defining Type: 0x40
		Has Default: False

	Field: <TriangleCount>k__BackingField
		Type: System.Int32
		Offset in Defining Type: 0x44
		Has Default: False

	Method: get_Parent:
		Accessibility: Public
		Return Type: MagicaCloth.CoreComponent
		File Offset 0x00C71E20
		Ram Offset 0x180c73020
		Virtual Method Slot: 65535

	Method: set_Parent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C80FC0
		Ram Offset 0x180c821c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.CoreComponent
			Default Value: 
	Method: get_MeshData:
		Accessibility: Public
		Return Type: MagicaCloth.MeshData
		File Offset 0x00C71E30
		Ram Offset 0x180c73030
		Virtual Method Slot: 12

	Method: set_MeshData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C81A60
		Ram Offset 0x180c82c60
		Virtual Method Slot: 13

		Parameter 0:
			Name: value
			Type: MagicaCloth.MeshData
			Default Value: 
	Method: get_TargetObject:
		Accessibility: Public
		Return Type: UnityEngine.GameObject
		File Offset 0x00C71E40
		Ram Offset 0x180c73040
		Virtual Method Slot: 65535

	Method: set_TargetObject:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C751B0
		Ram Offset 0x180c763b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.GameObject
			Default Value: 
	Method: get_Status:
		Accessibility: Public
		Return Type: MagicaCloth.RuntimeStatus
		File Offset 0x00C71F40
		Ram Offset 0x180c73140
		Virtual Method Slot: 65535

	Method: get_MeshIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C944C0
		Ram Offset 0x180c956c0
		Virtual Method Slot: 65535

	Method: set_MeshIndex:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C94920
		Ram Offset 0x180c95b20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_VertexCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C94660
		Ram Offset 0x180c95860
		Virtual Method Slot: 65535

	Method: set_VertexCount:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C94940
		Ram Offset 0x180c95b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_SkinningVertexCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C945D0
		Ram Offset 0x180c957d0
		Virtual Method Slot: 65535

	Method: set_SkinningVertexCount:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C94930
		Ram Offset 0x180c95b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_TriangleCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C94700
		Ram Offset 0x180c95900
		Virtual Method Slot: 65535

	Method: set_TriangleCount:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C94960
		Ram Offset 0x180c95b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: Init:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5C760
		Ram Offset 0x183c5d960
		Virtual Method Slot: 14

	Method: OnInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03C5C970
		Ram Offset 0x183c5db70
		Virtual Method Slot: 15

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5C5A0
		Ram Offset 0x183c5d7a0
		Virtual Method Slot: 16

	Method: OnEnable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5C930
		Ram Offset 0x183c5db30
		Virtual Method Slot: 17

	Method: OnDisable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5C8F0
		Ram Offset 0x183c5daf0
		Virtual Method Slot: 18

	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5CA30
		Ram Offset 0x183c5dc30
		Virtual Method Slot: 19

	Method: Finish:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 20

		Parameter 0:
			Name: bufferIndex
			Type: System.Int32
			Default Value: 
	Method: OnUpdateStatus:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03C5C9E0
		Ram Offset 0x183c5dbe0
		Virtual Method Slot: 65535

	Method: OnActive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 21

	Method: OnInactive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 22

	Method: IsMeshUse:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C74F60
		Ram Offset 0x180c76160
		Virtual Method Slot: 23

	Method: IsActiveMesh:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C74F60
		Ram Offset 0x180c76160
		Virtual Method Slot: 24

	Method: get_IsSkinning:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03C5CD00
		Ram Offset 0x183c5df00
		Virtual Method Slot: 65535

	Method: get_BoneCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C5CC20
		Ram Offset 0x183c5de20
		Virtual Method Slot: 65535

	Method: AddUseMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 25

		Parameter 0:
			Name: parent
			Type: System.Object
			Default Value: 
	Method: RemoveUseMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 26

		Parameter 0:
			Name: parent
			Type: System.Object
			Default Value: 
	Method: AddUseVertex:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C74F60
		Ram Offset 0x180c76160
		Virtual Method Slot: 27

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: fix
			Type: System.Boolean
			Default Value: 
	Method: RemoveUseVertex:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C74F60
		Ram Offset 0x180c76160
		Virtual Method Slot: 28

		Parameter 0:
			Name: vindex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: fix
			Type: System.Boolean
			Default Value: 
	Method: ResetFuturePrediction:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 29

	Method: ChangeUseUnityPhysics:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 30

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03C5C630
		Ram Offset 0x183c5d830
		Virtual Method Slot: 31

	Method: get_SaveDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D29A80
		Ram Offset 0x180d2ac80
		Virtual Method Slot: 65535

	Method: get_SaveDataVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00DBDC70
		Ram Offset 0x180dbee70
		Virtual Method Slot: 65535

	Method: GetVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 32

	Method: VerifyData:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x03C5CA80
		Ram Offset 0x183c5dc80
		Virtual Method Slot: 33

	Method: CreateVerifyData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03C5C560
		Ram Offset 0x183c5d760
		Virtual Method Slot: 34

	Method: GetInformation:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03C5C730
		Ram Offset 0x183c5d930
		Virtual Method Slot: 35

	Method: GetEditorPositionNormalTangent:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 36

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
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 37

	Method: GetEditorLineList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 38

	Method: .ctor:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03C5CBB0
		Ram Offset 0x183c5ddb0
		Virtual Method Slot: 65535

	Method: <Init>b__33_0:
		Accessibility: Private
		Return Type: System.Object
		File Offset 0x00C71E20
		Ram Offset 0x180c73020
		Virtual Method Slot: 65535
