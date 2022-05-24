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
		File Offset 0x004BFA30
		Ram Offset 0x1804c0630
		Virtual Method Slot: 65535

	Method: set_Parent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879920
		Ram Offset 0x18087a520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: MagicaCloth.CoreComponent
			Default Value: 
	Method: get_MeshData:
		Accessibility: Public
		Return Type: MagicaCloth.MeshData
		File Offset 0x0060E810
		Ram Offset 0x18060f410
		Virtual Method Slot: 12

	Method: set_MeshData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x006664C0
		Ram Offset 0x1806670c0
		Virtual Method Slot: 13

		Parameter 0:
			Name: value
			Type: MagicaCloth.MeshData
			Default Value: 
	Method: get_TargetObject:
		Accessibility: Public
		Return Type: UnityEngine.GameObject
		File Offset 0x00616DD0
		Ram Offset 0x1806179d0
		Virtual Method Slot: 65535

	Method: set_TargetObject:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00879290
		Ram Offset 0x180879e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: UnityEngine.GameObject
			Default Value: 
	Method: get_Status:
		Accessibility: Public
		Return Type: MagicaCloth.RuntimeStatus
		File Offset 0x00879260
		Ram Offset 0x180879e60
		Virtual Method Slot: 65535

	Method: get_MeshIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00109520
		Ram Offset 0x18010a120
		Virtual Method Slot: 65535

	Method: set_MeshIndex:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x011282B0
		Ram Offset 0x181128eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_VertexCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x018A9330
		Ram Offset 0x1818a9f30
		Virtual Method Slot: 65535

	Method: set_VertexCount:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x018A9340
		Ram Offset 0x1818a9f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_SkinningVertexCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A00D40
		Ram Offset 0x181a01940
		Virtual Method Slot: 65535

	Method: set_SkinningVertexCount:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01A01080
		Ram Offset 0x181a01c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_TriangleCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A00E60
		Ram Offset 0x181a01a60
		Virtual Method Slot: 65535

	Method: set_TriangleCount:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01A010A0
		Ram Offset 0x181a01ca0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: Init:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02094070
		Ram Offset 0x182094c70
		Virtual Method Slot: 14

	Method: OnInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02094280
		Ram Offset 0x182094e80
		Virtual Method Slot: 15

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02093EB0
		Ram Offset 0x182094ab0
		Virtual Method Slot: 16

	Method: OnEnable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02094240
		Ram Offset 0x182094e40
		Virtual Method Slot: 17

	Method: OnDisable:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02094200
		Ram Offset 0x182094e00
		Virtual Method Slot: 18

	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02094340
		Ram Offset 0x182094f40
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
		File Offset 0x020942F0
		Ram Offset 0x182094ef0
		Virtual Method Slot: 65535

	Method: OnActive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 21

	Method: OnInactive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 22

	Method: IsMeshUse:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
		Virtual Method Slot: 23

	Method: IsActiveMesh:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
		Virtual Method Slot: 24

	Method: get_IsSkinning:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02094610
		Ram Offset 0x182095210
		Virtual Method Slot: 65535

	Method: get_BoneCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02094530
		Ram Offset 0x182095130
		Virtual Method Slot: 65535

	Method: AddUseMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 25

		Parameter 0:
			Name: parent
			Type: System.Object
			Default Value: 
	Method: RemoveUseMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 26

		Parameter 0:
			Name: parent
			Type: System.Object
			Default Value: 
	Method: AddUseVertex:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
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
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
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
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 29

	Method: ChangeUseUnityPhysics:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 30

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x02093F40
		Ram Offset 0x182094b40
		Virtual Method Slot: 31

	Method: get_SaveDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x004BFA40
		Ram Offset 0x1804c0640
		Virtual Method Slot: 65535

	Method: get_SaveDataVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x012E6010
		Ram Offset 0x1812e6c10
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
		File Offset 0x02094390
		Ram Offset 0x182094f90
		Virtual Method Slot: 33

	Method: CreateVerifyData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02093E70
		Ram Offset 0x182094a70
		Virtual Method Slot: 34

	Method: GetInformation:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02094040
		Ram Offset 0x182094c40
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
		File Offset 0x020944C0
		Ram Offset 0x1820950c0
		Virtual Method Slot: 65535

	Method: <Init>b__33_0:
		Accessibility: Private
		Return Type: System.Object
		File Offset 0x004BFA30
		Ram Offset 0x1804c0630
		Virtual Method Slot: 65535
