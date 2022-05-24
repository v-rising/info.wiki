Type: MagicaCloth.VirtualMeshDeformer:
	Base Class: 
		MagicaCloth.BaseMeshDeformer

	Interfaces:
		MagicaCloth.IBoneReplace

	Nested Types:
		MagicaCloth.VirtualMeshDeformer/<>c__DisplayClass33_0

	Static Field: DATA_VERSION
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 1

	Field: renderDeformerList
		Type: System.Collections.Generic.List`1<MagicaCloth.MagicaRenderDeformer>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: renderDeformerHashList
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: renderDeformerVersion
		Type: System.Int32
		Offset in Defining Type: 0x58
		Has Default: False

	Field: mergeVertexDistance
		Type: System.Single
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: mergeTriangleDistance
		Type: System.Single
		Offset in Defining Type: 0x60
		Has Default: False

	Field: sameSurfaceAngle
		Type: System.Single
		Offset in Defining Type: 0x64
		Has Default: False

	Field: useSkinning
		Type: System.Boolean
		Offset in Defining Type: 0x68
		Has Default: False

	Field: maxWeightCount
		Type: System.Int32
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: weightPow
		Type: System.Single
		Offset in Defining Type: 0x70
		Has Default: False

	Field: boneList
		Type: System.Collections.Generic.List`1<UnityEngine.Transform>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: sharedChildMeshIndexList
		Type: System.Collections.Generic.List`1<System.Int32>
		Offset in Defining Type: 0x80
		Has Default: False

	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A90050
		Ram Offset 0x181a90c50
		Virtual Method Slot: 31

	Method: OnInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01A917B0
		Ram Offset 0x181a923b0
		Virtual Method Slot: 15

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A8FE30
		Ram Offset 0x181a90a30
		Virtual Method Slot: 16

	Method: OnActive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01A91610
		Ram Offset 0x181a92210
		Virtual Method Slot: 21

	Method: OnInactive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01A916D0
		Ram Offset 0x181a922d0
		Virtual Method Slot: 22

	Method: Finish:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 20

		Parameter 0:
			Name: bufferIndex
			Type: System.Int32
			Default Value: 
	Method: ReplaceBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A92140
		Ram Offset 0x181a92d40
		Virtual Method Slot: 39

		Parameter 0:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 
	Method: GetDeformer:
		Accessibility: Public
		Return Type: MagicaCloth.BaseMeshDeformer
		File Offset 0x00000400
		Ram Offset 0x180001000
		Virtual Method Slot: 65535

	Method: get_MergeVertexDistance:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x011DCD80
		Ram Offset 0x1811dd980
		Virtual Method Slot: 65535

	Method: get_MergeTriangleDistance:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x011DD2C0
		Ram Offset 0x1811ddec0
		Virtual Method Slot: 65535

	Method: get_SameSurfaceAngle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00E0E290
		Ram Offset 0x180e0ee90
		Virtual Method Slot: 65535

	Method: get_MaxWeightCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A92920
		Ram Offset 0x181a93520
		Virtual Method Slot: 65535

	Method: get_WeightPow:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x00E0DF20
		Ram Offset 0x180e0eb20
		Virtual Method Slot: 65535

	Method: get_RenderDeformerCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A92950
		Ram Offset 0x181a93550
		Virtual Method Slot: 65535

	Method: GetRenderDeformer:
		Accessibility: Public
		Return Type: MagicaCloth.MagicaRenderDeformer
		File Offset 0x01A913C0
		Ram Offset 0x181a91fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetRenderMeshDeformerIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A91420
		Ram Offset 0x181a92020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: deformer
			Type: MagicaCloth.RenderMeshDeformer
			Default Value: 
	Method: GetRenderDeformerMeshList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<MagicaCloth.MeshData>
		File Offset 0x01A91220
		Ram Offset 0x181a91e20
		Virtual Method Slot: 65535

	Method: IsMeshUse:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A91590
		Ram Offset 0x181a92190
		Virtual Method Slot: 23

	Method: IsActiveMesh:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A91510
		Ram Offset 0x181a92110
		Virtual Method Slot: 24

	Method: AddUseMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A8F9A0
		Ram Offset 0x181a905a0
		Virtual Method Slot: 25

		Parameter 0:
			Name: parent
			Type: System.Object
			Default Value: 
	Method: RemoveUseMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A91F60
		Ram Offset 0x181a92b60
		Virtual Method Slot: 26

		Parameter 0:
			Name: parent
			Type: System.Object
			Default Value: 
	Method: AddUseVertex:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A8FAD0
		Ram Offset 0x181a906d0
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
		File Offset 0x01A92090
		Ram Offset 0x181a92c90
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
		File Offset 0x01A92220
		Ram Offset 0x181a92e20
		Virtual Method Slot: 29

	Method: ChangeUseUnityPhysics:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A8FC20
		Ram Offset 0x181a90820
		Virtual Method Slot: 30

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: ChangeCalculation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A8FB80
		Ram Offset 0x181a90780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: GetEditorPositionNormalTangent:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A90280
		Ram Offset 0x181a90e80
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
		File Offset 0x01A905E0
		Ram Offset 0x181a911e0
		Virtual Method Slot: 37

	Method: GetEditorLineList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x01A90170
		Ram Offset 0x181a90d70
		Virtual Method Slot: 38

	Method: GetVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x000CA6D0
		Ram Offset 0x1800cb2d0
		Virtual Method Slot: 32

	Method: CreateVerifyData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A8FCB0
		Ram Offset 0x181a908b0
		Virtual Method Slot: 34

	Method: VerifyData:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x01A92290
		Ram Offset 0x181a92e90
		Virtual Method Slot: 33

	Method: GetInformation:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01A906F0
		Ram Offset 0x181a912f0
		Virtual Method Slot: 35

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A927D0
		Ram Offset 0x181a933d0
		Virtual Method Slot: 65535
