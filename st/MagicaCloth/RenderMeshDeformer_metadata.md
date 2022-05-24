Type: MagicaCloth.RenderMeshDeformer:
	Base Class: 
		MagicaCloth.BaseMeshDeformer

	Interfaces:
		MagicaCloth.IBoneReplace

	Nested Types:
		MagicaCloth.RenderMeshDeformer/RecalculateMode

	Static Field: DATA_VERSION
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 2

	Field: normalAndTangentUpdateMode
		Type: MagicaCloth.RenderMeshDeformer/RecalculateMode
		Offset in Defining Type: 0x48
		Has Default: False

	Field: sharedMesh
		Type: UnityEngine.Mesh
		Offset in Defining Type: 0x50
		Has Default: False

	Field: meshOptimize
		Type: System.Int32
		Offset in Defining Type: 0x58
		Has Default: False

	Field: renderer
		Type: UnityEngine.Renderer
		Offset in Defining Type: 0x60
		Has Default: False

	Field: meshFilter
		Type: UnityEngine.MeshFilter
		Offset in Defining Type: 0x68
		Has Default: False

	Field: skinMeshRenderer
		Type: UnityEngine.SkinnedMeshRenderer
		Offset in Defining Type: 0x70
		Has Default: False

	Field: originalBones
		Type: UnityEngine.Transform[]
		Offset in Defining Type: 0x78
		Has Default: False

	Field: boneList
		Type: UnityEngine.Transform[]
		Offset in Defining Type: 0x80
		Has Default: False

	Field: mesh
		Type: UnityEngine.Mesh
		Offset in Defining Type: 0x88
		Has Default: False

	Field: <IsChangePosition>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x90
		Has Default: False

	Field: <IsChangeNormalTangent>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x91
		Has Default: False

	Field: <IsChangeBoneWeights>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x92
		Has Default: False

	Field: oldUse
		Type: System.Boolean
		Offset in Defining Type: 0x93
		Has Default: False

	Field: <IsWriteSkip>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x94
		Has Default: False

	Method: get_IsChangePosition:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A821E0
		Ram Offset 0x181a82de0
		Virtual Method Slot: 65535

	Method: set_IsChangePosition:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A822B0
		Ram Offset 0x181a82eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IsChangeNormalTangent:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A821D0
		Ram Offset 0x181a82dd0
		Virtual Method Slot: 65535

	Method: set_IsChangeNormalTangent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A822A0
		Ram Offset 0x181a82ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IsChangeBoneWeights:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A821C0
		Ram Offset 0x181a82dc0
		Virtual Method Slot: 65535

	Method: set_IsChangeBoneWeights:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A82290
		Ram Offset 0x181a82e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_IsWriteSkip:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A82280
		Ram Offset 0x181a82e80
		Virtual Method Slot: 65535

	Method: set_IsWriteSkip:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A822C0
		Ram Offset 0x181a82ec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: GetDataHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A7FC90
		Ram Offset 0x181a80890
		Virtual Method Slot: 31

	Method: get_SharedMesh:
		Accessibility: Public
		Return Type: UnityEngine.Mesh
		File Offset 0x0010D690
		Ram Offset 0x18010e290
		Virtual Method Slot: 65535

	Method: OnValidate:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A81960
		Ram Offset 0x181a82560
		Virtual Method Slot: 65535

	Method: OnInit:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01A81130
		Ram Offset 0x181a81d30
		Virtual Method Slot: 15

	Method: OnActive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01A80F70
		Ram Offset 0x181a81b70
		Virtual Method Slot: 21

	Method: OnInactive:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01A81050
		Ram Offset 0x181a81c50
		Virtual Method Slot: 22

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7F730
		Ram Offset 0x181a80330
		Virtual Method Slot: 16

	Method: SetRecalculateNormalAndTangentMode:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01A81F10
		Ram Offset 0x181a82b10
		Virtual Method Slot: 65535

	Method: ChangeUseUnityPhysics:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7F6A0
		Ram Offset 0x181a802a0
		Virtual Method Slot: 30

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: ChangeCalculation:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7F600
		Ram Offset 0x181a80200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sw
			Type: System.Boolean
			Default Value: 
	Method: IsMeshUse:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A80EF0
		Ram Offset 0x181a81af0
		Virtual Method Slot: 23

	Method: IsActiveMesh:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A80E70
		Ram Offset 0x181a81a70
		Virtual Method Slot: 24

	Method: AddUseMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7F280
		Ram Offset 0x181a7fe80
		Virtual Method Slot: 25

		Parameter 0:
			Name: parent
			Type: System.Object
			Default Value: 
	Method: RemoveUseMesh:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A819B0
		Ram Offset 0x181a825b0
		Virtual Method Slot: 26

		Parameter 0:
			Name: parent
			Type: System.Object
			Default Value: 
	Method: get_IsRendererVisible:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01A821F0
		Ram Offset 0x181a82df0
		Virtual Method Slot: 65535

	Method: Finish:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A7F7C0
		Ram Offset 0x181a803c0
		Virtual Method Slot: 20

		Parameter 0:
			Name: bufferIndex
			Type: System.Int32
			Default Value: 
	Method: ReplaceBone:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A81D30
		Ram Offset 0x181a82930
		Virtual Method Slot: 39

		Parameter 0:
			Name: boneReplaceDict
			Type: System.Collections.Generic.Dictionary`2<UnityEngine.Transform, UnityEngine.Transform>
			Default Value: 
	Method: GetEditorPositionNormalTangent:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01A7FD30
		Ram Offset 0x181a80930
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
		File Offset 0x01A800B0
		Ram Offset 0x181a80cb0
		Virtual Method Slot: 37

	Method: GetEditorLineList:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<System.Int32>
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 38

	Method: GetVersion:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x000CA8F0
		Ram Offset 0x1800cb4f0
		Virtual Method Slot: 32

	Method: VerifyData:
		Accessibility: Public
		Return Type: MagicaCloth.Define/Error
		File Offset 0x01A81FF0
		Ram Offset 0x181a82bf0
		Virtual Method Slot: 33

	Method: GetTargetSharedMesh:
		Accessibility: Private
		Return Type: UnityEngine.Mesh
		File Offset 0x01A80CB0
		Ram Offset 0x181a818b0
		Virtual Method Slot: 65535

	Method: GetInformation:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x01A80180
		Ram Offset 0x181a80d80
		Virtual Method Slot: 35

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A821B0
		Ram Offset 0x181a82db0
		Virtual Method Slot: 65535
