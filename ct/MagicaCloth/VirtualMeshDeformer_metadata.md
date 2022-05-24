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
		File Offset 0x03620940
		Ram Offset 0x183621b40
		Virtual Method Slot: 31

	Method: OnInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x036220A0
		Ram Offset 0x1836232a0
		Virtual Method Slot: 15

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03620720
		Ram Offset 0x183621920
		Virtual Method Slot: 16

	Method: OnActive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03621F00
		Ram Offset 0x183623100
		Virtual Method Slot: 21

	Method: OnInactive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03621FC0
		Ram Offset 0x1836231c0
		Virtual Method Slot: 22

	Method: Finish:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 20

		Parameter 0:
			Name: bufferIndex
			Type: System.Int32
			Default Value: 
	Method: ReplaceBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03622A30
		Ram Offset 0x183623c30
		Virtual Method Slot: 39

		Parameter 0:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 
	Method: GetDeformer:
		Accessibility: Public
		Return Type: MagicaCloth.BaseMeshDeformer
		File Offset 0x00C83980
		Ram Offset 0x180c84b80
		Virtual Method Slot: 65535

	Method: get_MergeVertexDistance:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02B0DE60
		Ram Offset 0x182b0f060
		Virtual Method Slot: 65535

	Method: get_MergeTriangleDistance:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02B0E370
		Ram Offset 0x182b0f570
		Virtual Method Slot: 65535

	Method: get_SameSurfaceAngle:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x026483A0
		Ram Offset 0x1826495a0
		Virtual Method Slot: 65535

	Method: get_MaxWeightCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03623210
		Ram Offset 0x183624410
		Virtual Method Slot: 65535

	Method: get_WeightPow:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02648040
		Ram Offset 0x182649240
		Virtual Method Slot: 65535

	Method: get_RenderDeformerCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03623240
		Ram Offset 0x183624440
		Virtual Method Slot: 65535

	Method: GetRenderDeformer:
		Accessibility: Public
		Return Type: MagicaCloth.MagicaRenderDeformer
		File Offset 0x03621CB0
		Ram Offset 0x183622eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetRenderMeshDeformerIndex:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03621D10
		Ram Offset 0x183622f10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: deformer
			Type: MagicaCloth.RenderMeshDeformer
			Default Value: 
	Method: GetRenderDeformerMeshList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<MagicaCloth.MeshData>
		File Offset 0x03621B10
		Ram Offset 0x183622d10
		Virtual Method Slot: 65535

	Method: IsMeshUse:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03621E80
		Ram Offset 0x183623080
		Virtual Method Slot: 23

	Method: IsActiveMesh:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03621E00
		Ram Offset 0x183623000
		Virtual Method Slot: 24

	Method: AddUseMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03620290
		Ram Offset 0x183621490
		Virtual Method Slot: 25

		Parameter 0:
			Name: parent
			Type: System.Object
			Default Value: 
	Method: RemoveUseMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03622850
		Ram Offset 0x183623a50
		Virtual Method Slot: 26

		Parameter 0:
			Name: parent
			Type: System.Object
			Default Value: 
	Method: AddUseVertex:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x036203C0
		Ram Offset 0x1836215c0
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
		File Offset 0x03622980
		Ram Offset 0x183623b80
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
		File Offset 0x03622B10
		Ram Offset 0x183623d10
		Virtual Method Slot: 29

	Method: ChangeUseUnityPhysics:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03620510
		Ram Offset 0x183621710
		Virtual Method Slot: 30

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: ChangeCalculation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03620470
		Ram Offset 0x183621670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: GetEditorPositionNormalTangent:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03620B70
		Ram Offset 0x183621d70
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
		File Offset 0x03620ED0
		Ram Offset 0x1836220d0
		Virtual Method Slot: 37

	Method: GetEditorLineList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x03620A60
		Ram Offset 0x183621c60
		Virtual Method Slot: 38

	Method: GetVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D123C0
		Ram Offset 0x180d135c0
		Virtual Method Slot: 32

	Method: CreateVerifyData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036205A0
		Ram Offset 0x1836217a0
		Virtual Method Slot: 34

	Method: VerifyData:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x03622B80
		Ram Offset 0x183623d80
		Virtual Method Slot: 33

	Method: GetInformation:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03620FE0
		Ram Offset 0x1836221e0
		Virtual Method Slot: 35

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036230C0
		Ram Offset 0x1836242c0
		Virtual Method Slot: 65535
